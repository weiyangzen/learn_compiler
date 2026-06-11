# Research: sources/llvm-project/clang/lib/CodeGen/TargetInfo.h

Source group: `group-004895-086a0e8b443e`
Grouped report: `Docs/researches/groups/group-004895-086a0e8b443e_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetInfo.h`
Purpose: declares the `TargetCodeGenInfo` abstraction and factory functions for all supported target-specific codegen implementations.

Important symbols/configuration:
- `class TargetCodeGenInfo`: main virtual hook surface for target-specific codegen behavior.
- Owns `std::unique_ptr<ABIInfo> Info` and optional `std::unique_ptr<SwiftABIInfo> SwiftInfo`.
- Major hook groups:
  - ABI/call behavior: `checkFunctionABI`, `checkFunctionCallABI`, `wouldInliningViolateFunctionCallABI`, `isNoProtoCallVariadic`.
  - EH/return-address: `getSizeOfUnwindException`, `getDwarfEHStackPointer`, `initDwarfEHRegSizeTable`, `decodeReturnAddress`, `encodeReturnAddress`.
  - asm/builtin helpers: `testFPKind`, `adjustInlineAsmType`, `isScalarizableAsmOperand`, `addReturnRegisterOutputs`.
  - target/global/kernel handling: `setTargetAttributes`, `emitTargetMetadata`, `emitTargetGlobals`, `getDeviceKernelCallingConv`, `createEnqueuedBlockKernel`.
  - address space/pointer semantics: `getNullPointer`, `getGlobalVarAddressSpace`, `getSRetAddrSpace`, `getAddrSpaceOfCxaAtexitPtrParam`.
  - atomics/sync scopes: `getLLVMSyncScopeStr`, `getLLVMSyncScopeID`, `setTargetAtomicMetadata`.
  - CUDA/OpenCL/HLSL/WebAssembly hooks.
  - Security attrs helpers for branch protection and pointer auth.
- Nested `TargetOpenCLBlockHelper` interface for target-specific OpenCL block literal fields.
- Factory declarations: `createAArch64TargetCodeGenInfo`, `createAMDGPUTargetCodeGenInfo`, `createX86_64TargetCodeGenInfo`, etc.
- ABI enums: `AArch64ABIKind`, `ARMABIKind`, `PPC64_SVR4_ABIKind`, `WebAssemblyABIKind`, `X86AVXABILevel`.

Dependencies:
- Core CodeGen headers: `CGBuilder.h`, `CGValue.h`, `CodeGenModule.h`.
- AST/target/sync-scope definitions from Clang.
- LLVM forward declarations and small-string utilities.

Integration role:
- This header is the public interface boundary between generic CodeGen and target-specific lowering.
- All target implementation files derive from this API and are instantiated via the factory functions declared here.

Risks:
- Large virtual surface means target subclasses can silently miss required overrides if defaults look plausible.
- Some hooks interact subtly: address spaces, device kernels, ABI checks, and inline-asm typing can affect correctness across multiple CodeGen subsystems.

Study notes:
- Use this file as the map of extension points.
- Pair each virtual with `TargetInfo.cpp` for defaults and with target files under `Targets/` for real overrides.
