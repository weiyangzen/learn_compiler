# Research: sources/linux/scripts/generate_builtin_ranges.awk

## Purpose
`generate_builtin_ranges.awk` generates address range records mapping built-in module code/data ranges within vmlinux sections. It consumes `modules.builtin`, `vmlinux.map`, and optionally `vmlinux.o.map`.

## Important APIs/Data Structures
The main functions are `get_module_info(fn)` and `update_entry(osect, mod, soff, eoff)`. State maps include module names, object-to-module cache, section bases/sizes/anchors, section addends, output entries, and per-section counts.

## Control Flow
The first input builds a set of built-in module names. The second input parses GNU ld or LLVM lld linker-map records, records section bases and anchors, identifies section addends, and either emits ranges directly or decides `vmlinux.o.map` is needed. The third input handles vmlinux.o object ranges when final linking used `vmlinux.o`. The `END` block adds section anchors and prints sorted records.

## Dependencies
The script requires GNU awk features such as `ARGIND`, `strtonum()`, and `asorti()`. It also reads adjacent `.cmd` files to recover `DKBUILD_MODFILE` or `RUST_MODFILE` metadata.

## Integration Points
It is part of the kernel build pipeline for producing built-in module range metadata. Its output is sorted by adjusted address and includes anchor records for runtime address translation.

## Risks
Linker map formats are parsed with pattern matching and can change. The script strips high address prefixes to work around AWK integer limitations, assuming kernel address ranges do not need those bits for offsets. Missing `.cmd` files or module metadata cause objects to be skipped.

## Test/Build Signals
Validate with both GNU ld and lld map files, with and without `vmlinux.o.map` needs. Output should be strictly sorted and include anchors for sections with range entries.
