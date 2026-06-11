# Research: sources/llvm-project/llvm/include/llvm/IR/CallingConv.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/CallingConv.h`
- Defines the numeric calling-convention ID space used in LLVM IR.
- `CallingConv::ID` is `unsigned`, and the enum assigns stable numeric IDs for generic conventions (`C`, `Fast`, `Cold`, `Swift`, `Tail`, etc.) and many target-specific ones starting at `FirstTargetCC = 64`.
- The file is effectively a registry of ABI-facing identifiers, including GPU shader/kernel CCs, x86/ARM/AArch64/AMDGPU/RISCV variants, CHERIoT conventions, and `MaxID = 1023`.
- `constexpr bool isCallableCC(CallingConv::ID)` classifies conventions that cannot be called via normal call-like IR instructions, notably AMDGPU hardware entry points, `SPIR_KERNEL`, `PTX_Kernel`, and special chain/whole-wave conventions.
- Integration role: these IDs are embedded in IR and affect lowering, verifier behavior, and backend ABI decisions.
- Risks/study notes: numeric stability matters for bitcode/IR compatibility; comments document semantic restrictions such as varargs support and tail-call guarantees, but enforcement lives elsewhere.
