# Research: sources/llvm-project/clang/include/clang/Basic/OpenCLImageTypes.def

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OpenCLImageTypes.def`
- X-macro catalog of OpenCL image singleton types across read/write/read_write access modes.
- Important content:
  - Supports three inclusion styles: generic images, generic images with required extension, or full `IMAGE_TYPE(...)`.
  - Enumerates `image1d`, `image2d`, `image3d`, array/buffer/depth/MSAA variants.
  - MSAA variants are gated by `cl_khr_gl_msaa_sharing`.
- Dependencies/configuration:
  - Macro behavior changes based on whether the includer defines `GENERIC_IMAGE_TYPE`, `GENERIC_IMAGE_TYPE_EXT`, or `IMAGE_TYPE`.
- Integration role:
  - Central table for builtin type enumeration and access-qualified OpenCL image handling.
- Risks:
  - File emits many variants automatically; caller macro definitions must match the expected suffix/ID conventions.
- Study notes:
  - Access-qualified forms are generated systematically from one table, which is why the macro setup looks layered.
