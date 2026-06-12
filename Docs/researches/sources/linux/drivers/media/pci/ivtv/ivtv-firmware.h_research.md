# Research: sources/linux/drivers/media/pci/ivtv/ivtv-firmware.h

## Purpose
`ivtv-firmware.h` declares the firmware lifecycle functions implemented in `ivtv-firmware.c`. It exposes firmware initialization, version reporting, halt, MPEG decoder initialization, and health checking to the rest of the ivtv driver.

## Important APIs/Data Structures
- `int ivtv_firmware_init(struct ivtv *itv)` loads and starts firmware and initializes mailboxes.
- `void ivtv_firmware_versions(struct ivtv *itv)` logs encoder/decoder firmware revisions.
- `void ivtv_halt_firmware(struct ivtv *itv)` stops firmware and resets hardware blocks.
- `void ivtv_init_mpeg_decoder(struct ivtv *itv)` primes decoder playback on output-capable cards.
- `int ivtv_firmware_check(struct ivtv *itv, char *where)` verifies firmware health and may restart idle hardware.

## Control Flow
The header only declares functions. `ivtv-driver.c` calls init/version/decoder/halt paths during first open and removal, while `ivtv-fileops.c` calls the health check during open before allowing userspace access.

## Dependencies
It depends on `struct ivtv` being visible from including code. The implementations rely on firmware, mailbox, routing, and MMIO state, but the header itself contains only include guards and prototypes.

## Integration Points
- First-open initialization cannot complete without `ivtv_firmware_init()`.
- File open safety uses `ivtv_firmware_check()` to reject dead firmware.
- Removal uses `ivtv_halt_firmware()` before tearing down resources.
- Decoder-capable cards use `ivtv_init_mpeg_decoder()` after firmware load and during restart.

## Risks
Incorrect prototypes would break critical lifecycle integration. Callers must only invoke these functions after PCI memory has been mapped and `struct ivtv` is sufficiently initialized. Health checks can have side effects through restart, so call sites need to tolerate `-EAGAIN`.

## Test/Build Signals
Compilation validates declaration consistency. Runtime signals include successful firmware initialization on first open, revision logs, open-time firmware checks, and clean halt on module removal.
