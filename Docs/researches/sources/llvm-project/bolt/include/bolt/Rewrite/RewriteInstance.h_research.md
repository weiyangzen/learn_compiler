# Research: sources/llvm-project/bolt/include/bolt/Rewrite/RewriteInstance.h

## Purpose

`RewriteInstance.h` declares BOLT's main ELF binary rewriting driver. It owns the state and pipeline for discovering objects, reading relocations and metadata, processing profiles, disassembling functions, building CFGs, running passes, emitting/linking optimized code, updating metadata, and patching ELF output.

## Important APIs and Data Structures

- Public API: constructor, `create()`, destructor, `setProfile()`, `run()`, `compare()`, `getBinaryContext()`, `getTotalScore()`, `getInputFilename()`, and `getProfileReader()`.
- Pipeline helpers cover discovery, BOLT reserved storage, runtime init/fini, metadata stages, special sections, options, relocations, function selection, debug info, profile processing, disassembly, CFG construction, optimization, section mapping, output-value updates, and file rewrite.
- ELF helper macro `ELF_FUNCTION` dispatches to 32/64-bit and endian-specific template implementations.
- State includes `InputFile`, command-line args, `ToolPath`, `ProfileReader`, `BinaryContext`, `CFIReaderWriter`, `BOLTLinker`, output file, segment/dynamic-relocation data, symbol maps, debug rewriter, BAT, PLT section descriptions, section string table, name resolver, and fragment-name regex.

## Control Flow

Clients call `create()`, optionally `setProfile()`, then `run()`. The internal pipeline discovers file objects and sections, reads metadata and relocations, preprocesses profile/debug data, disassembles and builds CFGs, runs metadata hooks and optimization passes, emits code into an intermediate object, links and maps final addresses, updates debug/auxiliary metadata, and rewrites ELF headers, dynamic data, symbols, notes, GOT, relocations, and output file contents.

## Dependencies

The header depends on BOLT core context/linker/metadata/name resolution, profile readers, debug and CFI helpers, LLVM ELF/Object APIs, regex, string-table building, and many BOLT section/function abstractions.

## Integration Points

This class is the top-level coordinator for ELF BOLT operation. It integrates `BinaryContext`, `BinaryPassManager`, profile readers, metadata rewriters, runtime libraries, JITLink, debug rewriting, BAT, and ELF-specific patching.

## Risks

Pipeline ordering is fragile: many methods require section discovery, relocation processing, profile attribution, or CFG state to already exist. ELF-specific patching must preserve ABI-visible structures such as program headers, dynamic tables, symbol tables, GOT, and relocation sections. Runtime init/fini relocation updates can break instrumented binaries if the selected dynamic entry is wrong. Constructor failure requires callers to use `create()` or inspect `Err`.

## Test and Build Signals

Build signals include successful ELF target compilation across supported endian/class variants. Behavioral signals include valid rewritten ELF binaries, correct relocation and symbol patching, working instrumentation runtime init/fini, preserved debug/unwind metadata when requested, successful BAT emission, and pass pipeline execution on relocation and non-relocation inputs.
