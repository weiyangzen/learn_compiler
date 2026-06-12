# Research: sources/linux/tools/perf/util/print_insn.h

## Purpose
`print_insn.h` declares perf helpers for printing sampled instruction bytes and disassembly.

## Important APIs/Data Structures
- `PRINT_INSN_IMM_HEX` is a print option flag for immediate formatting.
- `sample__fprintf_insn_asm()` disassembles a `perf_sample` with thread, machine, file, and address-location context.
- `sample__fprintf_insn_raw()` prints raw sample bytes.
- `fprintf_insn_asm()` disassembles an arbitrary byte buffer with explicit mode and IP.

## Control Flow
Callers choose sample-based or buffer-based helpers. The implementation may fall back from assembly to raw sample bytes when disassembly fails.

## Dependencies
- Standard size and file headers.
- Forward declarations for perf sample, thread, machine, and address-location structures; integer types such as `u8` and `uint8_t` must be visible through including context.

## Integration Points
- Shared by perf script/report code that renders instruction samples.
- Exposes a small stable layer over the Capstone-specific implementation.

## Risks
- Header relies on external type definitions for `u8`, `uint8_t`, and `uint64_t`, so include order matters.
- Option flags must remain synchronized with Capstone wrapper interpretation.

## Test/Build Signals
- Build coverage comes from instruction display callers.
- Tests should compile sample and raw disassembly users and verify fallback behavior through the implementation.
