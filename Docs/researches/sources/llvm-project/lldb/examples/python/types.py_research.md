# Research: sources/llvm-project/lldb/examples/python/types.py

## Purpose

`types.py` implements an LLDB Python command and standalone script for inspecting C/C++ class and struct layouts. It reports member offsets, nested class/struct members, bitfields, vtable pointer padding, and total padding bytes/percentage.

## Important APIs and Data Structures

- `create_types_options(for_lldb_command)` builds the shared `optparse` command-line parser.
- `regex_option_callback()` compiles skip-type regular expressions and expands `--std` to `^std::`.
- `verify_type()` prints a top-level type and delegates recursive layout analysis.
- `verify_type_recursive()` walks `SBType.members`, tracks byte offsets, emits padding rows, and recurses into nested class/struct members.
- `check_padding_command()` is the LLDB command entry point for `check_padding`.
- `parse_all_struct_class_types()` is an LLDB command decorator entry point that creates targets and lists all class/struct types.
- `verify_types()` chooses target modules and type names, then runs verification.

## Control Flow

The module first tries to import `lldb`; if that fails on Darwin, it searches known Xcode/framework Python locations. In LLDB command mode, `check_padding_command` parses shell-like command text and verifies types in the current target. In standalone mode, `__main__` creates an `SBDebugger`, parses executable paths plus target options, creates targets, and verifies each one.

Recursive verification maintains `prev_end_offset` and `base_offset` while iterating members. Gaps become `<PADDING>` records, polymorphic first-member offsets can synthesize `_vptr`, bitfields print bit ranges, and skip regexes terminate recursion for matching type names.

## Dependencies

The script depends on LLDB Python APIs including `SBDebugger`, `SBTarget`, `SBModule`, `SBType`, type class constants, and LLDB command registration. It also uses `platform`, `os`, `re`, `signal`, `sys`, `subprocess`, `optparse`, `shlex`, and `time`.

## Integration Points

`__lldb_init_module()` registers `check_padding`. The script also provides `parse_all_struct_class_types` through `@lldb.command`. It integrates with debug-info producers through LLDB type metadata and can be run against executables outside an interactive LLDB session.

## Risks

Padding results depend on complete and accurate debug info. Recursive traversal can be noisy or expensive on large modules without `--type`, `--module`, or skip regexes. The Darwin fallback path uses `subprocess.check_output` and string/path assumptions. The exception handling around option parsing is broad and returns minimal diagnostics.

## Test/Build Signals

Useful signals include importing in LLDB, `command script import` registering `check_padding`, standalone execution creating targets successfully, expected padding output for known test structs, `--std` avoiding recursive standard-library expansion, and clean behavior when modules or type names are missing.
