# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMAsmPrinter.cpp

Source group: `group-006471-1cb104625987`
Grouped report: `Docs/researches/groups/group-006471-1cb104625987_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMAsmPrinter.cpp`
Purpose: implements `ARMAsmPrinter`, converting ARM `MachineInstr`/`MachineFunction` state into GAS-style assembly / MC emission, including ARM-specific pseudo lowering, ELF attribute emission, unwind annotations, jump tables, constant pools, and target-specific security/instrumentation sequences.

Important symbols/configuration:
- Core lifecycle:
  - `runOnMachineFunction` initializes `AFI`, `MCP`, tracks promoted globals, computes module-level `OptimizationGoals`, emits function body/XRay tables/thumb indirect pads.
  - `emitStartOfAsmFile`, `emitEndOfAsmFile`, `emitFunctionEntryLabel`, `emitFunctionBodyEnd`.
- Symbol and operand printing:
  - `PrintSymbolOperand`, `printOperand`, `PrintAsmOperand`, `PrintAsmMemoryOperand`.
  - Handles ARM target flags like `MO_LO16`, `MO_HI16`, byte-lane fragments, and special inline-asm modifiers (`P`, `q`, `y`, `B`, `L`, `M`, `Q`, `R`, `e`, `f`, `H`).
- ELF/MachO/COFF behavior:
  - `GetARMGVSymbol` selects local/global/stub/nonlazy/import symbol forms per object format.
  - `emitNonLazySymbolPointer` and Mach-O end-of-file stub emission.
  - COFF function symbol typing in `runOnMachineFunction`.
- ABI/build attributes:
  - `emitAttributes` emits AEABI attributes based on triple, target features, PIC/ROPI/RWPI, module flags, denormal/exception settings, FP ABI, `wchar_size`, `min_enum_size`, PAC/BTI flags, and R9 usage.
- Constant pools and jump tables:
  - `GetCPISymbol`, `emitMachineConstantPoolValue`, `emitJumpTableAddrs`, `emitJumpTableInsts`, `emitJumpTableTBInst`, `getCodeViewJumpTableInfo`.
  - Tracks `InConstantPool` to bracket data regions correctly.
- Unwind/EH support:
  - `EmitUnwindingInstruction` translates frame-setup instructions into ARM EHABI streamer annotations.
  - Special handling for remapped Thumb1 high-register saves and synthesized prologue constants.
- Security/instrumentation:
  - `EmitKCFI_CHECK_ARM32`, `EmitKCFI_CHECK_Thumb2`, `EmitKCFI_CHECK_Thumb1`, `LowerKCFI_CHECK`.
  - PAC/BTI-related attribute emission.
  - Speculation barrier pseudo lowering and Windows SEH pseudo handling.
- Pseudo/manual lowerings:
  - Large `emitInstruction` switch lowers PIC pseudos, constant-pool markers, jump tables, special calls (`BX_CALL`, `tBX_CALL`), SJLJ setjmp/longjmp pseudos, patchable function entries, trap mnemonics, Branch Future pseudos.
  - Auto-generated lowering included via `ARMGenMCPseudoLowering.inc`.

Dependencies:
- ARM backend internals: `ARMAsmPrinter.h`, `ARM.h`, `ARMConstantPoolValue.h`, `ARMMachineFunctionInfo.h`, `ARMTargetMachine.h`, `ARMTargetObjectFile.h`, `ARMInstPrinter`, `ARMMCAsmInfo`, target streamer types.
- LLVM MC/CodeGen/IR infrastructure: `MCStreamer`, `MCExpr` hierarchy, `MachineJumpTableInfo`, `MachineModuleInfo*`, `Module`, `DataLayout`, `Mangler`, `TargetRegistry`.
- ABI/object-format specific support: `COFF.h`, `ARMBuildAttributes.h`.

Integration role:
- Final ARM backend lowering step before textual assembly / object emission.
- Encodes many ABI- and platform-visible details: symbol naming, unwind directives, `.ARM.attributes`, jump-table layout, interworking thunks, KCFI trap sequences, Mach-O stubs, Windows SEH records.
- Acts as a convergence point for earlier passes that leave ARM-specific pseudos in MIR.

Risks:
- `emitInstruction` is large and highly stateful; regressions can be very target/mode/format specific.
- `OptimizationGoals` are accumulated across functions and collapsed to `0` on conflict; module attribute output depends on cross-function consistency.
- KCFI lowering relies on exact register liveness assumptions (`r2`, `r3`, `r12`) and immediate encodability assertions.
- Unwind emission has many opcode-specific paths and state maps (`EHPrologueRemappedRegs`, `EHPrologueOffsetInRegs`); unsupported patterns `llvm_unreachable`.
- Constant-pool symbol handling explicitly works around CPI index mismatch with the base `AsmPrinter`; this is brittle if upstream indexing rules change.
- Thumb interworking details (bit-0 clearing, v4t indirect pads, Thumb jump-table alignment) are correctness-critical.

Study notes:
- Best read in layers: file/module lifecycle, symbol resolution, attributes, constant pools/jump tables, unwind logic, then `emitInstruction`.
- The manual lowering switch shows which ARM pseudos survive late enough to be the asm printer’s responsibility.
- Security-related recent logic is concentrated in KCFI lowering and PAC/BTI attribute emission.
