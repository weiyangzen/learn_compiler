# Research: sources/llvm-project/bolt/test/AArch64/tls.c

## Purpose
- Test checks that BOLT can process binaries with TLS relocations
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Functions/declarations detected: processAddr, main.
- Relocation tokens present: R_AARCH64_TLSDESC_ADR_PAGE21, R_AARCH64_TLSDESC_LD64_LO12_NC, R_TLSLE_ADD_TPREL_HI12, R_TLSLE_ADD_TPREL_LO12_NC, R_AARCH64_TLSIE_ADR_GOTTPREL_PAGE21, R_AARCH64_TLSIE_LD64_GOTTPREL_LO12_NC.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags -no-pie %s -o %t.exe -Wl,-q \ | RUN:   -Wl,--unresolved-symbols=ignore-all \ | RUN:   -fuse-ld=lld \ | RUN:   -nostdlib | RUN: llvm-bolt %t.exe -o %t.bolt | ... (14 RUN directives total)

## Dependencies
- Lit constraints: REQUIRES: system-linux.
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, llvm-objdump.
- Requires LLD-specific linking behavior in the test pipeline.
- The test is Linux-specific through lit `system-linux` gating.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.
- TLS relocation behavior differs across linkers, shared-library mode, and target ABI details.

## Test/Build Signals
- Source size: 45 lines, 1482 bytes.
- RUN directives: 14.
- FileCheck coverage uses CHECK, CHECK-NEXT and samples expectations such as: CHECK:      adrp    x0; CHECK-NEXT: R_AARCH64_TLSDESC_ADR_PAGE21     tbssstruct
- Feature gates observed: REQUIRES: system-linux.
