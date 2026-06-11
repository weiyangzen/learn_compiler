# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/EHStreamer.h

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/EHStreamer.h`
- Purpose: declares the generic EH streaming framework shared by multiple exception-handling emitters.
- Important symbols: internal structs `PadRange`, `ActionEntry`, `CallSiteEntry`, and `CallSiteRange` define the logical LSDA model; protected APIs include `computeActionsTable`, `computePadMap`, `computeCallSiteTable`, `emitExceptionTable`, and `emitTypeInfos`.
- Dependencies/configuration: extends `AsmPrinterHandler`; depends on `LandingPadInfo`, `MachineInstr`, `MachineModuleInfo`, and `MCSymbol`.
- Integration role: provides a reusable base for target-specific EH emitters to plug into `AsmPrinter` lifecycle and either reuse or override call-site/type-info behavior.
- Risks/study notes: nullability in `CallSiteEntry` is semantically meaningful (`BeginLabel`/`EndLabel` can mean function bounds; `LPad == nullptr` means cleanup-only/no landing pad), so subclass overrides must preserve those conventions.
