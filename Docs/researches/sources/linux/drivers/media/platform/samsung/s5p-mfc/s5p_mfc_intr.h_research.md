# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_intr.h

## Purpose
`s5p_mfc_intr.h` declares the MFC interrupt wait and cleanup helpers shared by the driver’s command, PM, encoder, decoder, and hardware-operation code.

## Important APIs/Data Structures
- `s5p_mfc_wait_for_done_ctx()` waits for a command completion on a specific codec context.
- `s5p_mfc_wait_for_done_dev()` waits for a command completion on the device-level queue.
- `s5p_mfc_clean_ctx_int_flags()` resets context interrupt fields before command submission.
- `s5p_mfc_clean_dev_int_flags()` resets device interrupt fields before command submission.
- The header includes `s5p_mfc_common.h`, exposing `struct s5p_mfc_ctx` and `struct s5p_mfc_dev`.

## Control Flow
The header itself has no executable flow. It establishes that callers should use a clean-wait sequence: clear relevant interrupt flags, submit a firmware command, then wait for the expected return command.

## Dependencies
It depends on the common MFC header for structure and command definitions. Consumers depend on this header to avoid duplicating wait-helper prototypes.

## Integration Points
Version-specific operation files call the cleanup and wait helpers around firmware commands. Encoder volatile controls and stream-stop paths use the context wait to synchronize with sequence or frame completion.

## Risks
The API exposes the `interrupt` argument only for context waits, so callers must choose carefully between interruptible and non-interruptible waits. Failure return semantics are defined by `s5p_mfc_intr.c` and are not negative errno values.

## Test/Build Signals
A successful driver build confirms declarations match definitions. Runtime validation is indirect: firmware command paths must wake and complete through these helpers without deadlocks or stale interrupt state.
