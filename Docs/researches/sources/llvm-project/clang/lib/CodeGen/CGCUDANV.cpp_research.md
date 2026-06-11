# Research: sources/llvm-project/clang/lib/CodeGen/CGCUDANV.cpp

Source group: `group-004873-7a038261d121`
Grouped report: `Docs/researches/groups/group-004873-7a038261d121_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGCUDANV.cpp`
Purpose: concrete `CGCUDARuntime` implementation for NVIDIA-style CUDA runtime handling, including CUDA, HIP, and LLVM offload-launch variants.

Important symbols/configuration:
- `CGNVCUDARuntime`: owns runtime-specific lowering state.
- `Prefix`: selects runtime namespace (`cuda`, `hip`, `llvm`) from language options.
- Tracking structures:
  - `KernelInfo`, `EmittedKernels`
  - `KernelHandles`, `KernelStubs`
  - `VarInfo`, `DeviceVars`
  - `GpuBinaryHandle`, `RelocatableDeviceCode`, `DeviceMC`
- Key methods:
  - `getDeviceSideName`: mangles names for device-side identity, including RDC externalization suffixes.
  - `emitDeviceStub`, `emitDeviceStubBodyLegacy`, `emitDeviceStubBodyNew`: generate host launch stubs for old/new launch APIs.
  - `prepareKernelArgs` and `prepareKernelArgsLLVMOffload`: pack launch arguments in CUDA/HIP ABI-specific layouts.
  - `makeRegisterGlobalsFn`: emits runtime registration calls for kernels, globals, textures, surfaces, managed vars.
  - `makeModuleCtorFunction` / `makeModuleDtorFunction`: register/unregister fat binaries and registration callbacks.
  - `transformManagedVars`: rewrites HIP managed variables into indirection through runtime-populated globals.
  - `createOffloadingEntries`: emits linker-visible offloading metadata instead of ctor-based registration in newer flows.
  - `getKernelHandle`: uses direct function identity for CUDA, separate global handle for HIP.

Dependencies:
- Core CodeGen: `CGCUDARuntime`, `CGCXXABI`, `CodeGenFunction`, `CodeGenModule`, ABI type conversion.
- LLVM IR construction, `ConstantInitBuilder`, offloading utility helpers, VFS for reading fatbin files.
- Strongly keyed off `LangOpts`, target triple, CUDA SDK feature checks, RDC/offloading mode.

Integration role:
- Main bridge from Clang-emitted host/device declarations to CUDA/HIP runtime ABI.
- Responsible for object-file sections, fatbin wrapper globals, runtime entrypoint naming, and offloading metadata.
- Finalization path decides whether registration happens through constructors/destructors or linker-driven offloading entries.

Risks:
- Heavy mode matrix: CUDA vs HIP vs `OffloadViaLLVM`, legacy vs new launch, RDC vs non-RDC, Mach-O vs ELF naming.
- ABI details are brittle: section names, fatbin magic values, handle variable naming, launch function spellings, alignment rules.
- `replaceManagedVar` rewrites uses through constant-expression chains; this is correctness-sensitive IR surgery.
- Constructor/destructor logic assumes loader sequencing for HIP one-time registration.

Study notes:
- Read `emitDeviceStub*`, `makeRegisterGlobalsFn`, and `finalizeModule` together; they define the full host-side lifecycle.
- Track how `DeviceVarFlags` flow from `handleVarRegistration` into either runtime calls or offloading entries.
- `getKernelHandle` is a good summary of the CUDA vs HIP symbol model difference.
