# 3D print mesh samples

![Actual fixture geometry showing a shared non-manifold edge, a closed tetrahedron, an open cube with a detached triangle, a closed cube, and a 2D mark next to its relief](assets/mesh-samples.png)

Use these small binary STLs to tell a hole, a shared edge, and a detached surface apart before slicing. The files are synthetic, reusable and free under the [MIT License](LICENSE). Download each STL from its file page with **Download raw file**, or download the repository ZIP.

| File | Size at 1:1, X × Y × Z (mm) | Faces | Open edges | Non-manifold edges | Edge-connected shells |
| --- | --- | ---: | ---: | ---: | ---: |
| [Two tetrahedra sharing an edge](samples/zero-open-edges-non-manifold.stl) | 20 × 40 × 20 | 8 | 0 | 1 | 1 |
| [Closed tetrahedron](samples/closed-tetrahedron-control.stl) | 20 × 20 × 20 | 4 | 0 | 0 | 1 |
| [Cube with a hole and a detached triangle](samples/hole-and-floating-island.stl) | 31 × 20 × 26 | 11 | 7 | 0 | 2 |
| [Closed cube](samples/closed-cube-control.stl) | 20 × 20 × 20 | 12 | 0 | 0 | 1 |
| [Logo relief](samples/logo-relief.stl) from [this monochrome PNG](samples/logo-mark.png) | 50 × 25 × 3.5 | 1,412 | 0 | 0 | 1 |

The shared edge belongs to four triangles. You can reproduce the contrast in the [non-manifold mesh walkthrough](https://stlcarve.com/repair-non-manifold-figurine/) or open the raw files in the [STLCarve browser inspector](https://stlcarve.com/). A single shell here means connected through shared edges. The two tetrahedra therefore count as one shell, even though their joint has no solid interior. In the open-cube sample there are four edges around the absent face and three around the separate triangle.

For the relief, open the PNG in the site's **2D Logo Relief** tab. Use threshold **128**, no inversion, width **50 mm**, base **2 mm** and raised height **1.5 mm**. Export the binary STL. The three Z levels are 0, 2 and 3.5 mm. Check the impression direction in your own workflow before using a design as a stamp.

## Compare at 1:1 in a slicer

STL stores numbers without a unit. Treat these coordinates as millimetres, keep scale at **100% on every axis**, and decline any suggested inch or metre conversion. Retain the supplied orientation and compare one file per project. A build-plate translation changes position without changing dimensions. Keep the same printer, nozzle, layer height and support settings for both runs of each pair.

| Slicer | Import and dimension check | Compare the layer paths |
| --- | --- | --- |
| Bambu Studio | Use **Add** or drag the STL onto the plate. Select the object, open **Scale**, and compare the millimetre dimensions with the table. | Record any import warning before using repair. Click **Slice plate**, open **Preview**, and scrub from the first layer up through both lobes or the missing roof. |
| PrusaSlicer | Use **File → Import → Import STL/OBJ/AMF/3MF** or drag in the STL. Select it and check **Scale factors** and **Size** under Object manipulation. | Record the object warning, then use **Slice now**. Scrub Preview and check for a missing lobe or unexpected contour. Where available, **Split to objects** is useful for inspecting the detached component separately after the baseline comparison. |
| UltiMaker Cura | Use **File → Open File(s)** or drag in the STL. Select the object, open **Scale** and check the three sizes in mm. | Keep the same Mesh Fixes profile for both files. Click **Slice** and use the **Preview** layer slider. Note any warnings, missing surfaces or automatically reconstructed areas. |

The listed counts come from inspecting the original files. A slicer may repair, ignore, or reinterpret a defect and produce toolpaths anyway. Compare the raw diagnostic with layer preview and record your slicer version and profile. These fixtures carry no claim of a successful physical print.
