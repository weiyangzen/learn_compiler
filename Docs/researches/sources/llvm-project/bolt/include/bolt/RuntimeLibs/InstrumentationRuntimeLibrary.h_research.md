# Research: sources/llvm-project/bolt/include/bolt/RuntimeLibs/InstrumentationRuntimeLibrary.h

## Purpose

`InstrumentationRuntimeLibrary.h` declares the runtime-library integration for BOLT instrumentation mode. It emits counter/table data and links runtime support that records execution profile data from an instrumented binary.

## Important APIs and Data Structures

- `InstrumentationRuntimeLibrary` derives from `RuntimeLibrary`.
- `setSummary()` installs an `InstrumentationSummary`.
- `addRuntimeLibSections()` registers `.bolt.instr.counters`.
- `adjustCommandLineOptions()` validates and adapts options for instrumentation.
- `emitBinary()` emits runtime data through an `MCStreamer`.
- `link()` links runtime support code.
- Private helpers `buildTables()` and `emitTablesAsELFNote()` create table data used by the runtime library.
- `Summary` owns instrumentation metadata.

## Control Flow

The instrumentation pipeline builds a summary of inserted counters and control-flow metadata, stores it in the runtime library, adds required runtime sections, emits counter/table data, and links runtime code. At runtime, the support library uses the emitted non-allocatable note/table data and counters to write profile output when the program finishes.

## Dependencies

The header depends on `InstrumentationSummary`, `RuntimeLibrary`, `BinaryContext`, `MCStreamer`, `BOLTLinker`, and standard `unique_ptr`.

## Integration Points

`RewriteInstance` and instrumentation passes use this class when `opts::Instrument` is enabled. It connects compiler-inserted instrumentation data to the external runtime object linked through `BOLTLinker`.

## Risks

The summary must match emitted counters and table layout exactly or runtime profile writing will be corrupt. `.bolt.instr.counters` must be preserved and mapped correctly in the output binary. ELF note table emission is intentionally non-allocatable, so runtime code must read it from the executable file rather than memory.

## Test and Build Signals

Build signals include instrumentation runtime compilation and successful static runtime linking. Behavioral signals include `.bolt.instr.counters` in output, valid emitted tables, successful runtime init/fini execution, profile file generation after instrumented execution, and reader acceptance of the generated profile.
