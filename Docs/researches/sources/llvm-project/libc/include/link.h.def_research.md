# Research: sources/llvm-project/libc/include/link.h.def

## Purpose

`sources/llvm-project/libc/include/link.h.def` is the generated-header template for public `link.h`. It wraps the common libc prelude, link-related macro definitions, ELF declarations, and the HdrGen `%%public_api()` insertion point.

## Important APIs and Data Structures

The primary contract is the `LLVM_LIBC_LINK_H` include guard plus the `%%public_api()` splice where declarations from `link.yaml` are emitted.

## Control Flow

HdrGen expands this template by preserving the fixed includes, replacing `%%public_api()` with generated declarations, and writing the guarded public header.

## Dependencies

It directly includes `__llvm-libc-common.h`, `llvm-libc-macros/link-macros.h`, `elf.h`. The generated public API is driven by the sibling `link.yaml` specification.

## Integration Points

`link.h` integrates libc's dynamic-linker declarations with `<elf.h>` and `llvm-libc-macros/link-macros.h`, so users see `dl_iterate_phdr`-related types and macros through one System V compatibility header.

## Risks

The template assumes `<elf.h>` and link macros are available before generated declarations. Any mismatch between this template and `link.yaml` can produce missing types or duplicate public definitions.

## Test/Build Signals

Build signals are successful template expansion and compilation of a translation unit including generated `link.h`. Test signals include public API presence, include guard behavior, and compatibility with ELF/linker type declarations.
