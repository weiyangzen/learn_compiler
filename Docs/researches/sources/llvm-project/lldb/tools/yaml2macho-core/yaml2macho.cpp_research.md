# Research: sources/llvm-project/lldb/tools/yaml2macho-core/yaml2macho.cpp

## Purpose
Implements the `yaml2macho-core` executable, converting a YAML core specification plus command-line overrides into a Mach-O core file.

## Important APIs/data structures
Important APIs include command-line options `-i`, `-o`, `-u`, `-L`, and `-A`; helper `get_fields_from_delimited_string`; parsed `CoreSpec`; writer functions for threads, segments, LC_NOTEs, memory bytes, and Mach-O header fields.

## Control flow
Main parses options, reads the YAML file, adds command-line binary/addressability overrides, performs a first pass to compute load-command sizes, aligns the first payload offset to 4096 bytes, clears buffers, performs a second pass with real file offsets, writes the Mach-O header and load commands, then seeks and writes aligned memory and LC_NOTE payloads.

## Dependencies
Depends on all local yaml2macho-core modules, LLVM command-line support, LLVM Mach-O constants, and C file/stat APIs.

## Integration points
Integrates the parser and all writer modules into a complete file-generation pipeline. Outputs are consumed by LLDB core-file loading tests and workflows requiring synthetic Mach-O cores.

## Risks
Many error paths abort with `exit(1)`. `-L` parsing assumes a comma and both parts are present. The two-pass offset logic must stay consistent with any writer changes. Sparse output relies on `fseek` rather than writing explicit padding bytes.

## Test/build signals
Build signal is the `yaml2macho-core` tool target. Runtime signals are successful YAML input read, deterministic output file generation, and LLDB/Mach-O readers accepting the resulting core.
