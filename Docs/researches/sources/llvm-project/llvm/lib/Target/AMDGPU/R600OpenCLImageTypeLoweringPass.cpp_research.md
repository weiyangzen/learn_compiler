# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600OpenCLImageTypeLoweringPass.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600OpenCLImageTypeLoweringPass.cpp`
Purpose: module pass that lowers OpenCL image/sampler helper calls into implicit kernel arguments and constant resource IDs for R600 OpenCL kernels. Important symbols: helper names like `llvm.OpenCL.image.get.size`, metadata constants such as `opencl.kernels`, `kernel_arg_*`, `__llvm_image_size`, `__llvm_image_format`, and pass methods `addImplicitArgs`, `replaceImageAndSamplerUses`, `transformKernels`; it depends on LLVM IR cloning and exact OpenCL kernel metadata layout. Integration/risk: it recreates kernel functions with expanded signatures, updates metadata, and erases old calls/functions, so function pointers become invalid; it only handles image2d/image3d and sampler types visible in metadata and is strict about metadata shape/order.
