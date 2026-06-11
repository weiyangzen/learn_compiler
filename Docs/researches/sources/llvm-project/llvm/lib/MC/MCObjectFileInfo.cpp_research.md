# Research: sources/llvm-project/llvm/lib/MC/MCObjectFileInfo.cpp

Source group: `group-006358-6b64de7a9c8e`
Grouped report: `Docs/researches/groups/group-006358-6b64de7a9c8e_research.md`

## `sources/llvm-project/llvm/lib/MC/MCObjectFileInfo.cpp`
Purpose: centralizes per-object-format section layout for LLVM MC. `MCObjectFileInfo::initMCObjectFileInfo` dispatches on `MCContext::ObjectFileType` and populates canonical section pointers, unwind/debug encodings, and format-specific metadata sections used later by streamers, assemblers, and writers.

Important symbols/configuration:
- `useCompactUnwind(const Triple&)` encodes Darwin-only compact unwind policy, with arch/OS gating for `aarch64`, watch ABI, simulators, macOS >= 10.6, and XROS.
- Format initializers `initMachOMCObjectFileInfo`, `initELFMCObjectFileInfo`, `initGOFFMCObjectFileInfo`, `initCOFFMCObjectFileInfo`, `initSPIRVMCObjectFileInfo`, `initWasmMCObjectFileInfo`, `initXCOFFMCObjectFileInfo`, `initDXContainerObjectFileInfo` assign `TextSection`, `DataSection`, debug sections, unwind sections, TLS sections, and assorted special-purpose sections.
- `FDECFIEncoding` is object/arch dependent. ELF logic is especially ABI-sensitive: MIPS PIC special case, large code model handling for `ppc64/aarch64/x86_64`, `bpf` absolute sdata8, `hexagon` PC-relative vs absolute, `xtensa` sdata4.
- ELF also sets `SFrameABIArch`, `.eh_frame` type/flags, `.sframe`, `.llvm.callgraph`, `.stack_sizes`, `.llvm_stats`, pseudo probe sections, and many DWARF5 / DWO / DWP sections.
- Mach-O logic sets `SupportsCompactUnwindWithoutEHFrame`, `OmitDwarfIfHaveCompactUnwind`, `CompactUnwindDwarfEHFrameOnly`, and maps PPC “coal” sections differently from other arches.
- Helper accessors `getDwarfComdatSection`, `getCallGraphSection`, `getStackSizesSection`, `getBBAddrMapSection`, `getKCFITrapSection`, `getPseudoProbeSection`, `getPseudoProbeDescSection`, `getPCSection` synthesize per-function/per-group sections, mostly with ELF `SHF_LINK_ORDER` or COFF associative COMDAT behavior.

Dependencies/integration:
- Heavy dependence on `MCContext` section factories such as `getELFSection`, `getMachOSection`, `getCOFFSection`, etc.; this file does not emit content, it defines where later components emit.
- Consumes target facts from `Triple`, `MCAsmInfo`, `MCContext` unwind/debug options, and binary-format constants from `ELF.h`, `COFF.h`, `GOFF.h`, `Wasm.h`, `SFrame.h`.
- Integration role is cross-cutting: every later MC emission path relies on these cached section objects and policy bits being correct.

Risks:
- Many ABI quirks are encoded as hardcoded conditionals; adding a new arch/OS/object format requires touching multiple branches and defaulting incorrectly can silently misplace debug/unwind data.
- Several comments flag known compromises: ELF LSDA is emitted read-only despite relocatable pointers; GOFF initializer is called twice and works around reused context state.
- COMDAT/group naming for pseudo probe descriptors intentionally encodes function hash to avoid ODR collisions; any naming mismatch would affect linker deduplication behavior.

Study notes:
- Read this as the MC layer’s “section ABI table”.
- The most important conceptual split is between “default section pointers” set at init time and “derived associated sections” created later from a specific text section via link-order/COMDAT helpers.
- ELF and Mach-O contain most policy complexity; SPIR-V and DXContainer are intentionally minimal.
