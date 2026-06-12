# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/Breakpad/Inputs/basic-macho.yaml

## Purpose
This YAML builds a minimal x86_64 Mach-O executable for Breakpad symbol-file tests on Mach-O images.

## Important APIs/Data Structures
It defines a `!mach-o` with `LC_SEGMENT_64` commands for `__PAGEZERO` and `__TEXT`, a single `__TEXT,__text` section at `0x100000ff0`, and an `LC_UUID` of `B3051760-22B1-7D7B-39F9-240E077D625B`.

## Control Flow
The fixture contains no meaningful source-level flow. Test flow converts it with `yaml2obj`, loads it in LLDB, and matches Breakpad module records by UUID/address.

## Dependencies
It depends on LLVM Mach-O YAML support and LLDB's Mach-O object parser.

## Integration Points
It is used by Breakpad tests that need a Mach-O recipient image rather than ELF. The UUID and text section address are key integration points with `.sym` records.

## Risks
UUID or address edits can break symbol-file matching. The minimal load-command set should remain compatible with LLDB's Mach-O loader expectations.

## Test and Build Signals
Signals include successful object generation, LLDB recognizing the Mach-O, and Breakpad symbols attaching to the expected module.
