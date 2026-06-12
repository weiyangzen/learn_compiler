# Research: sources/linux/drivers/gpu/drm/sti/sti_awg_utils.c

## Purpose
Generates firmware-style AWG instruction words for STi display data-enable timing.

## Important APIs/data structures
Exports `sti_awg_generate_code_data_enable_mode()`. Internal pieces include `enum opcode`, `awg_generate_instr()`, `awg_generate_line_signal()`, `AWG_MAX_ARG`, `AWG_OPCODE_OFFSET`, and `AWG_DELAY`.

## Control flow
The public function emits optional trailing-line replay, loops over active lines generating per-line DE high/low signaling, emits replay instructions in chunks no larger than 1023, and emits optional blanking-line replay. `awg_generate_instr()` encodes opcodes/arguments into `ram_code` and advances `instruction_offset`, splitting long instructions where needed.

## Dependencies
Depends on DRM logging and definitions from `sti_awg_utils.h`.

## Integration points
Built into `sti-drm.o` and likely consumed by STi timing/video generator code that needs AWG RAM programming.

## Risks
Errors are accumulated with bitwise OR, so the original failing operation is not preserved beyond a negative aggregate. `instruction_offset` must stay below `AWG_MAX_INST`; timing values that expand too much return `-EINVAL`. Negative adjustments such as `AWG_DELAY` require valid caller timing.

## Test/build signals
Compile coverage through `CONFIG_DRM_STI`. Functional validation is generated RAM code fitting within 64 instructions and producing expected DE timing on hardware.
