# Research: sources/llvm-project/cross-project-tests/tools/llvm-objdump/ARM/lit.local.cfg

## Purpose

`tools/llvm-objdump/ARM/lit.local.cfg` restricts ARM objdump tests to builds that include the ARM target.

## Important APIs/Data Structures

- `config.targets_to_build` is checked for `ARM`.
- `config.unsupported` disables the directory when ARM is absent.

## Control Flow

During lit discovery, the file evaluates whether `ARM` is in the configured targets. If not, it marks the local directory unsupported.

## Dependencies

It depends on the parent lit site configuration exposing `targets_to_build`. Individual tests still require tools such as clang, ld.lld, llvm-objdump, obj2yaml, and FileCheck.

## Integration Points

The gate protects tests like `plt.c`, whose RUN lines compile ARM and Thumb ELF shared objects and inspect disassembly.

## Risks

The check only covers target registration, not linker or tool availability. If ARM support exists but lld is missing, individual tests must skip or fail through their own `REQUIRES`.

## Test/Build Signals

A build without ARM should skip this directory. With ARM enabled, tests are discoverable and further filtered by their own requirements.
