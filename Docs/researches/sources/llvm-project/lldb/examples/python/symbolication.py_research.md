# Research: sources/llvm-project/lldb/examples/python/symbolication.py

## Purpose
`symbolication.py` provides reusable classes and a command-line entry point for symbolicating raw load addresses with LLDB. It can create or reuse targets, load images at recorded section addresses or slides, resolve symbols, include inline call parents, and optionally disassemble nearby instructions.

## Important APIs and Data Structures
`Address` represents one load address and caches its `SBAddress`, `SBSymbolContext`, textual symbolication, original description, and inline status. `Section` represents a named load-address range and parses strings like `__TEXT=0x1000`, `__TEXT=0x1000-0x2000`, or `__TEXT=0x1000+0x1000`. `Image` models an executable image with path, UUID, arch, version, identifier, section infos, slide, module, symbol file, and synthesized symbol records. `Symbolicator` owns a debugger/target and images, creates targets, finds images containing addresses, lazily adds modules, masks ARM thumb bits, and returns lists of `Address` objects for inline stacks.

Utility functions print module sections/symbols and format disassembly around a PC. `Symbolicate(debugger, command_args)` parses CLI options and drives symbolication.

## Control Flow
For existing targets, `Symbolicator.InitWithSBTarget()` snapshots loaded modules into `Image` objects. For command-line use, `Symbolicate()` creates an `Image` from `--file`, adds `--section` ranges and `--slide`, creates a target, then iterates input addresses. `Symbolicator.symbolicate()` ensures a target exists, avoids lazy module loading for live processes, optionally adds the image containing the address, constructs an `Address`, calls `Address.symbolicate()`, and walks `GetParentOfInlinedScope()` to append inline parent frames.

## Dependencies
The file imports `lldb`, `optparse`, `os`, `plistlib`, `re`, `shlex`, `sys`, `time`, `uuid`, `json`, and `tempfile`. Some imports are unused in the shown implementation but reflect crash-log/symbolication lineage.

## Integration Points
Integration is through LLDB SB APIs: target/module creation, module UUID lookup, section load-address setting, symbol context resolution, line entries, inlined blocks, instruction lists, and module section/symbol iteration. `Image.add_module()` can synthesize JSON object descriptions for modules with section and symbol data when `obj_dir` is supplied.

## Risks
`Address.symbolicate()` returns `False` when symbolication was already cached, which is surprising for repeated calls. CLI handling assumes `symbolicator.symbolicate()` returns an iterable; unresolved addresses can produce `None` and then fail during iteration. `if __name__ == "__main__"` calls `SBDebugger.Destroy(debugger)` without the `lldb.` prefix. Path and UUID resolution are minimal unless subclasses override `locate_module_and_debug_symbols()`. Live-process detection changes lazy-loading behavior.

## Test/Build Signals
There are no tests. Smoke tests should symbolicate a known address from a known file with `--file`, `--arch`, and section or slide information; run verbose mode to inspect loaded images; and validate inline-frame expansion for optimized code with inline debug info.
