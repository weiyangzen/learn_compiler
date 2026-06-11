# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportKernelRuntimeHandles.cpp

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportKernelRuntimeHandles.cpp`
Purpose: Externalizes special globals used as OpenCL block-enqueue runtime handles so the runtime can locate them in the final object.  
Key symbols/config: `exportKernelRuntimeHandles`, legacy/new PM pass wrappers, special section name `.amdgpu.kernel.runtime.handle`; matching kernels with associated metadata also get external linkage and protected visibility.  
Dependencies/integration: walks module globals/functions, inspects section names and `MD_associated`, and updates linkage/DSO-local/visibility properties.  
Risks/study notes: transformation is narrow and section-name driven; comments note this is a workaround for lacking a better IR linkage/metadata model for “externally visible at object level but link-renamable” handles.
