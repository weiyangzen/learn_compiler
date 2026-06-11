# Research: sources/llvm-project/clang/lib/Headers/endian.h

Source group: `group-004933-ee0294a61c73`
Grouped report: `Docs/researches/groups/group-004933-ee0294a61c73_research.md`

## `sources/llvm-project/clang/lib/Headers/endian.h`
- Purpose: portable fallback `endian.h` for Clang when the platform does not provide one via `#include_next`.
- Important symbols/configuration: defines `LITTLE_ENDIAN`, `BIG_ENDIAN`, `PDP_ENDIAN`, `BYTE_ORDER`, plus compatibility aliases `__BYTE_ORDER`, `__LITTLE_ENDIAN`, `__BIG_ENDIAN`, `__PDP_ENDIAN`.
- Implementation pattern: conversion macros (`htobe16`, `htole32`, `be64toh`, etc.) are compile-time-selected from `__BYTE_ORDER__`; they either cast directly or apply `__builtin_bswap16/32/64`.
- Dependencies/integration role: uses `<stdint.h>` fixed-width types and compiler byte-order macros. `__CLANG_ENDIAN_CAST` abstracts C vs C++ cast syntax so the same macro bodies work in both languages.
- Risks: behavior changes completely if a system `endian.h` exists, so this is a fallback compatibility layer rather than a guaranteed implementation; only little- and big-endian are supported, with `#error` for anything else.
- Study notes: each macro evaluates its argument once in the visible definition; PDP endianness is named for compatibility but no host/network conversion family is implemented for it.
