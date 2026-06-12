# Research: sources/llvm-project/bolt/lib/RuntimeLibs/InstrumentationRuntimeLibrary.cpp

## Purpose
This file implements BOLT's instrumentation runtime-library integration. It validates command-line and binary preconditions, emits the instrumentation metadata consumed by the runtime, links `libbolt_rt_instr.a` or a user-specified runtime library, and serializes instrumentation tables into Mach-O data or an ELF note.

## Important APIs/Data Structures
`opts::RuntimeInstrumentationLib` names the runtime archive, while external instrumentation options control filenames, PID behavior, sleep time, conservative mode, counter clearing, fork waiting, and jump-table handling. `InstrumentationRuntimeLibrary::adjustCommandLineOptions()` enforces requirements for relocations, entry point discovery, static executable dumping, and incompatible fork/PID options.

`emitBinary()` emits global symbols such as `__bolt_instr_locations`, `__bolt_instr_max_size`, `__bolt_num_counters`, `__bolt_instr_filename`, and `__bolt_instr_binpath`. It uses `Summary`, whose vectors include counters, indirect-call descriptions, indirect-call target descriptions, and function descriptions. `link()` resolves and loads the runtime library, then records `__bolt_instr_start`, `__bolt_instr_fini`, and optionally `__bolt_instr_clear_counters`. `buildTables()` serializes indirect-call, target, function, edge, call, entry-node, and string-table data. `emitTablesAsELFNote()` wraps the serialized table with `BinarySection::encodeELFNote()`.

## Control Flow
Before instrumentation proceeds, `adjustCommandLineOptions()` rejects binaries without relocations, forces `-jump-tables=move`, rejects missing entry points, requires `-instrumentation-sleep-time=N` for static executables, and rejects simultaneous wait-for-forks and append-PID modes.

`emitBinary()` creates an ELF `.bolt.instr.counters` section or a Mach-O `__BOLT,__counters` section, page-aligns it, and emits counter storage followed by runtime-visible configuration globals and strings. For Mach-O, it also emits `__bolt_instr_tables` into a separate `__BOLT,__tables` section.

`link()` uses the shared `RuntimeLibrary` resolver/loader, skips runtime entry lookup for Mach-O, and for ELF requires `__bolt_instr_fini` and `__bolt_instr_start`. It stores their addresses and emits serialized instrumentation tables as `.bolt.instr.tables`.

`buildTables()` sorts indirect target descriptions by final output address so the runtime can do fast lookup, then writes fixed-width binary records and appends the string table.

## Dependencies
This file depends on BOLT core structures (`BinaryContext`, `BinaryFunction`, `BinarySection`, `JumpTable`, `BOLTLinker`) and the instrumentation summary type declared by the runtime-library header. LLVM dependencies include `MCStreamer`, command-line support, alignment helpers, sorting, and raw string streams. It also depends on the runtime implementation's binary table contract, documented inline as synchronized with `runtime/instr.cpp:readDescriptions()`.

## Integration Points
The emitted globals are the ABI between rewritten binaries and the instrumentation runtime library. `BOLTLinker` provides the loaded runtime code and symbol lookup. `BinaryContext` supplies object format, page size, pointer size, MC context, section registration, and address translation. Instrumentation passes populate `Summary`; this file serializes that state and exposes it to runtime code. Jump-table handling is integrated through the forced `JTS_MOVE` mode because instrumentation needs stable moved tables.

## Risks
The table format is manually serialized with fixed 4-byte and 8-byte writes, so any mismatch with the runtime reader can corrupt profile collection. Several option violations and missing runtime symbols terminate the process. `emitBinary()` tracks `EmitOffset` manually for alignment; mistakes in size accounting could misalign runtime-visible data. Static executable support depends on sleep-time based dumping. Sorting indirect targets mutates `Summary->IndCallTargetDescriptions`, which callers must tolerate.

## Test/Build Signals
Build signals include successful compilation of BOLT runtime-library support and availability of `libbolt_rt_instr.a`. Runtime tests should cover ELF and Mach-O emission, missing relocations, missing entry point, static executable sleep-time enforcement, fork/PID option conflicts, missing runtime symbols, instrumentation table note creation, and profile dumping from binaries with direct counters, indirect calls, function descriptions, and moved jump tables. Informational output about forcing jump tables, runtime entry address, and clear procedure address confirms the expected link path.
