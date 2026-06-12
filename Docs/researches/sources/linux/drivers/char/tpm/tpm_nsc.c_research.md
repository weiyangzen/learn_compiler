# Research: sources/linux/drivers/char/tpm/tpm_nsc.c

## Purpose
- Implements the National Semiconductor TPM transport exposed through the Super I/O configuration space and a two-byte I/O region.
- Handles a small command/status protocol that predates the more common TIS FIFO interface.

## Important APIs and Data Structures
- `struct tpm_nsc_priv` stores the TPM I/O base.
- `wait_for_stat()` and `nsc_wait_for_ready()` poll device readiness and buffer flags.
- `tpm_nsc_send()` writes a command sequence with `NORMAL`, payload bytes, and `EOC`.
- `tpm_nsc_recv()` reads until `F0` and validates that the device ended with `EOC`.
- `init_nsc()` performs Super I/O detection, base discovery, platform-device creation, and chip registration.

## Control Flow
- Module init probes the Super I/O ID at `TPM_ADDR` or the alternate Super I/O base, registers a tiny platform driver, enables the DPM logical device, allocates a platform device, and reserves the TPM I/O window.
- Send first writes `CANCEL` as a workaround for lockups, waits for ready, enters normal mode, streams bytes, and ends with `EOC`.
- Receive waits for `F0`, confirms normal mode, drains bytes until end-of-command, validates the final status byte, and returns the TPM header's big-endian length.
- Cleanup unregisters the chip and releases the reserved region.

## Dependencies
- Depends on raw I/O port access, Super I/O index/data programming, a synthetic platform device, and the TPM core.
- Does not use interrupts or TIS helpers.

## Integration Points
- Registers a `platform_driver` named `tpm_nsc`, but the actual hardware discovery happens manually in module init rather than via firmware enumeration.
- Uses generic TPM suspend/resume PM callbacks once the chip is registered.

## Risks
- Hardware discovery and activation are highly board-specific and rely on Super I/O assumptions that are easy to break on unsupported variants.
- The module creates its own platform device and uses `dev.release` for teardown, which is an uncommon pattern and sensitive to ordering mistakes.
- The send path's initial `CANCEL` "hammer" documents underlying hardware fragility.

## Test/Build Signals
- Build signal: standalone module init/exit path rather than bus-driven probing.
- Runtime signal: successful probe emits revision and detailed debug dumps of Super I/O configuration registers.
- Fault signal: timeouts around `IBF`, `IBR`, `OBF`, `F0`, or ready polling are the main observable transport failures.
