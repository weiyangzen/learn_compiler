# Research: sources/llvm-project/bolt/test/X86/linux-version.S

## Purpose

`sources/llvm-project/bolt/test/X86/linux-version.S` drives several Linux banner encodings to verify BOLT kernel-version detection and warning behavior for supported, unsupported, malformed, or unknown version strings. It is a X86 BOLT assembly lit test with 64 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `foo`, `linux_banner`.
- Local labels and CFG anchors: `foo`, `linux_banner`.
- Special sections/tables: `__ksymtab`, `__ksymtab_gpl`.
- Lit/BOLT options: `--check-prefix=CHECK-A`, `--check-prefix=CHECK-B`, `--check-prefix=CHECK-C`, `--check-prefix=CHECK-D`, `--image-base=0xffffffff80000000,--no-dynamic-linker,--no-eh-frame-hdr`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 16 RUN directive(s), 8 CHECK assertion(s), and 2 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 16 RUN directive(s) and FileCheck matches such as:
- `%clang -DB -target x86_64-unknown-unknown \`
- `%clang -DC -target x86_64-unknown-unknown \`
- `%clang -DD -target x86_64-unknown-unknown \`
- `ret` Requirements: system-linux.
