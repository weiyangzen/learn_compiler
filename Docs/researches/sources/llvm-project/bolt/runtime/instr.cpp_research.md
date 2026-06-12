# Research: sources/llvm-project/bolt/runtime/instr.cpp

## Purpose

`instr.cpp` is BOLT's freestanding runtime instrumentation library. It initializes counter storage in instrumented binaries, records indirect-call targets at runtime, reconstructs profile data from BOLT-emitted metadata, writes fdata profiles, supports periodic profile dumping in a child process, and provides naked entry/fini/indirect-call trampolines.

## Important APIs and Data Structures

- Extern BOLT-defined symbols describe counters, metadata tables, runtime options, output file names, and trampoline entry points.
- `BumpPtrAllocator` provides mmap-backed stack-like allocation with optional shared mappings.
- `SimpleHashTable` stores indirect-call target counts and call-flow totals without reallocating.
- `IndirectCallHashTable`, `CallFlowHashTable`, and `CallFlowEntryBase` track per-callsite targets and aggregate callee flow.
- Metadata structs mirror BOLT-emitted tables: `Location`, `CallDescription`, `IndCallDescription`, `IndCallTargetDescription`, `EdgeDescription`, `InstrumentedNode`, `EntryNode`, and `FunctionDescription`.
- `ProfileWriterContext` stores mapped metadata pointers, string table access, file descriptors, and call-flow state.
- CFG reconstruction uses `Graph`, `Node`, `Edge`, and `NodeToCallsMap`.
- Public C entry points include `__bolt_instr_setup()`, `__bolt_instr_start()`, `__bolt_instr_fini()`, `__bolt_instr_data_dump()`, `__bolt_instr_clear_counters()`, `__bolt_instr_indirect_call()`, and `__bolt_instr_indirect_tailcall()`.

## Control Flow

Startup enters `__bolt_instr_start()`, saves all registers, calls `__bolt_instr_setup()`, restores registers, and jumps to BOLT's start trampoline. Setup installs indirect-call handler pointers, computes the text base delta, remaps the counter range writable, allocates shared or private metadata storage, initializes the global allocator, mutex, and per-callsite indirect-call hash tables, and optionally forks a watcher process for periodic dumps.

Indirect-call instrumentation routes through naked handlers. They save machine state, load the target address and callsite ID from the saved stack frame, call `instrumentIndirectCall()`, restore state, and return to the generated handler exit sequence. The handler increments a per-callsite hash-table entry, using conservative locking when requested.

Profile dumping obtains an exclusive write mutex, truncates or rewinds the output file, maps the instrumented binary or uses supplied library contents, finds `.bolt.instr.tables`, builds a call-flow table, and walks every serialized `FunctionDescription`. For each function, `Graph` reconstructs CFG edge frequencies from explicit counters, leaf-node counters, and inferred spanning-tree edges, then writes edge and call records. After direct edges and calls, the runtime writes indirect-call records and adds synthetic `[unknown]` caller records when callee entry frequencies exceed known call counts.

Finalization calls the original fini trampoline and writes a final profile when no watcher is active. The watcher process sleeps, detects parent or process-group death, periodically dumps profiles, and optionally clears counters between dumps.

## Dependencies

The file depends on `common.h`, architecture save/restore macros and syscall wrappers, optional ELF definitions from `elf.h`, BOLT's instrumentation metadata layout, generated symbols emitted by BOLT passes, direct Linux procfs access for binary-path discovery, mmap/open/readlink/getdents/lseek/ftruncate/fsync/fork/kill/nanosleep syscalls, and Apple getter stubs for the limited Mach-O path.

## Integration Points

This runtime is tightly coupled to BOLT's `Passes/Instrumentation.cpp` metadata and symbol emission. X86/AArch64/RISC-V target builders generate callsite instrumentation sequences that call these handlers. BOLT command-line instrumentation options configure globals consumed here, including output filename, sleep time, maximum allocation size, PID suffixing, no-clear behavior, conservative locking, and fork waiting.

## Risks

The runtime deliberately avoids libc, global constructors, `.bss`, ordinary allocation, and cross-object dependencies, so small C++ changes can accidentally introduce unsupported runtime requirements. Metadata parsing assumes exact layout compatibility with BOLT's emitter. CFG frequency inference tolerates some inconsistent flow by clamping negative inferred counts, which can hide conservative-CFG inaccuracies. Counter remapping with `MAP_FIXED` must match BOLT-emitted counter addresses. Naked handlers are ABI- and stack-layout-sensitive; incorrect offsets corrupt application state. Non-conservative mode can drop indirect-call updates under contention.

## Test and Build Signals

Build signals include successful freestanding compilation into `bolt_rt_instr` on supported architectures and no unexpected standard-library dependencies. Functional signals include instrumented binaries starting and finishing normally, valid fdata output, correct edge/call frequencies on known CFGs, indirect-call target recording, periodic dump behavior, counter clearing, PID-suffixed output, shared counter behavior across forks when configured, and successful metadata discovery in `.bolt.instr.tables`.
