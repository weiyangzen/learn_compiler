# Research: sources/llvm-project/lld/ELF/Config.h

## Purpose

This header defines the central configuration and context types for lld’s ELF linker. It collects option enums, command-line-derived configuration fields, synthetic section ownership, global linker state, diagnostics helpers, and the `LinkerDriver` interface.

## Important APIs/data structures

Important enums model option domains: `ELFKind`, `BsymbolicKind`, `BuildIdKind`, `CGProfileSortKind`, `DiscardPolicy`, `ICFLevel`, `StripPolicy`, `UnresolvedPolicy`, `OrphanHandlingPolicy`, `SortSectionPolicy`, `Target2Policy`, `ARMVFPArgKind`, `SeparateSegmentKind`, `GnuStackKind`, `LtoKind`, `GcsPolicy`, `ZicfilpPolicy`, `ZicfissPolicy`, and `ReportPolicy`.

`AArch64PauthAbiCoreInfo`, `SymbolVersion`, `VersionDefinition`, and `LoadJob` store specialized option and input-loading state. `LinkerDriver` owns high-level file creation, loading, machine inference, LTO compilation, and link dispatch.

`Config` is the large command-line and derived-configuration aggregate. It includes strings, vectors, option booleans, section-ordering fields, LTO fields, target properties, relocation policy, ELF class/endian flags, and memory-tagging settings.

`InStruct` owns linker-generated synthetic sections. `Ctx : CommonLinkerContext` owns `Config`, the driver, target, linker script pointer, output sections, synthetic sections, symbol table, input files, diagnostics state, and many global link-time side tables.

## Control flow

The header does not implement the link pipeline, but it defines the state passed through it. `Ctx` construction creates the driver and gives most ELF subsystems a shared state object. The driver populates `Config`, creates/loads inputs, infers the target, and dispatches to an ELF-class-specific link.

During the link, components read `ctx.arg` for options, create synthetic sections in `ctx.in`, append `ctx.inputSections`, update `ctx.sym` generated symbols, record diagnostics in `ctx.undefErrs` and related structures, and use `ctx.target` for architecture-specific behavior.

## Dependencies

The header includes common lld context and error handling, balanced partitioning types, LLVM ADT containers, ELF constants, option lists, cache pruning, codegen, compression, endian, filesystem, glob patterns, and tar writer support. It forward-declares many ELF classes to avoid heavier includes.

## Integration points

Almost every ELF linker source includes or depends on `Config.h` either directly or through other headers. Architecture backends read `ctx.arg` and `ctx.in`, section orderers read profile and ordering options, DWARF support reads input-file context, and writer/driver code mutates most fields.

## Risks

`Config` is a broad mutable global, so initialization order and default values are critical. Many booleans are command-line surface area with subtle interactions, such as relaxation, PIC/static/shared modes, TLS behavior, LTO, section ordering, and security properties. `Ctx` fields initialized by later phases, such as writer output sections and buffers, must not be read too early. Atomic flags and mutex-protected diagnostics indicate that some phases are parallel and require careful synchronization.

## Test/build signals

This header is compile-tested by nearly the whole `lldELF` target. Functional signals come from option parsing tests, target-selection tests, LTO tests, synthetic-section tests, diagnostics tests, section-ordering tests, and cross-target relocation tests that exercise combinations of `Config` and `Ctx` fields.
