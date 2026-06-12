# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_bswap.c

## Purpose
This verifier test checks byte-swap operations for 16-, 32-, and 64-bit values and verifies that byte-swap resets register identity/range information where needed.

## Important APIs and Data Structures
Programs `bswap_16`, `bswap_32`, and `bswap_64` return annotated swapped constants. Macro-generated range tests exercise byte-swap with scalar ranges. `bswap_reset_reg_id` is a negative test expecting unbounded stack pointer arithmetic rejection. A `dummy_test` covers unsupported CPUv4 compiler/JIT configurations.

## Control Flow
The positive programs load constants, apply BPF endian/byte-swap instructions, and return results. The reset-id test applies byte-swap to a register involved in pointer arithmetic to ensure stale range identity is not reused unsafely.

## Dependencies
The file depends on BPF endian instruction support, socket program verification, and compiler/JIT support gates for newer instruction forms.

## Integration Points
The verifier selftest runner checks annotated return values and failure messages.

## Risks
Instruction availability varies by target CPU version. The dummy fallback exists to keep builds meaningful when a feature is unavailable.

## Test/Build Signals
Expected signals are correct return values for byte-swap sizes and verifier rejection for the reset-reg-id negative case.
