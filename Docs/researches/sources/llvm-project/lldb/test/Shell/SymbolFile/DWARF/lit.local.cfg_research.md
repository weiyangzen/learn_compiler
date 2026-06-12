# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/lit.local.cfg

## Purpose

This local lit configuration declares which file suffixes in the LLDB `Shell/SymbolFile/DWARF` directory are test files. It is a one-line configuration file rather than an executable test fixture.

## Important APIs/Data Structures

The only API-like object is `config.suffixes`, assigned to `['.cpp', '.m', '.mm', '.s', '.test', '.ll', '.c', '.yaml']`. This tells lit to discover C/C++/Objective-C, assembly, textual `.test`, LLVM IR, and YAML object tests in this directory.

## Control Flow

When lit enters this directory, it evaluates the local config and overrides or augments suffix discovery for the DWARF shell tests. There is no runtime control flow inside the file beyond assigning the suffix list.

## Dependencies

It depends on LLVM's lit test runner and the inherited `config` object provided by the LLDB test suite. The suffixes must match the file extensions used by tests in this directory.

## Integration Points

This integrates with the LLDB shell-test discovery pipeline. Without it, some hand-written DWARF fixtures such as `.s`, `.ll`, `.yaml`, or `.test` files might not be collected by lit as tests.

## Risks

The risk is accidental omission or addition of suffixes: omitting a suffix can silently drop tests from the suite, while adding broad suffixes can make helper inputs run as tests. Changes here have directory-wide impact even though the file is tiny.

## Test and Build Signals

The build signal is lit discovering the expected files under `Shell/SymbolFile/DWARF`. There are no FileCheck lines in this file; validation comes from test-suite enumeration and successful execution of files with these suffixes.
