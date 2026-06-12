# Research: sources/linux/drivers/media/rc/nuvoton-cir.c

## Purpose
Drives Nuvoton/Winbond W836x7HG-style CIR PNP devices. It initializes CIR and wake logical devices, reports raw received IR samples to rc-core, and programs wakeup filters from encoded scancodes.

## Important APIs/Data Structures
- `struct nvt_dev` is the driver-private state used throughout the file for rc-core state, RX buffering, config register ports, CIR/Wake I/O bases, IRQ, chip identity, and carrier state.
- `nvt_efm_enable()`/`nvt_efm_disable()` and config-register helpers enter/leave extended function mode and access logical device configuration.
- `nvt_cir_reg_read()`/`nvt_cir_reg_write()` and wake variants access runtime CIR and wake registers.
- `nvt_ir_raw_set_wakeup_filter()` encodes rc-core wake scancodes into wake FIFO byte patterns.
- `nvt_cir_isr()` handles shared IRQ status, FIFO overrun, receive trigger, and packet-end events.
- `nvt_open()`/`nvt_close()` enable and disable the CIR logical device around rc-core users.
- `nvt_probe()` detects chip type, validates PNP resources, initializes both logical devices, registers rc-core, requests regions/IRQ, and creates the `wakeup_data` sysfs file.

## Control Flow
- Probe activates the PNP device, validates CIR and wake I/O ranges plus IRQ, detects the chip, initializes logical devices in extended function mode, and programs CIR/Wake registers.
- The rc device is registered as raw IR with all decoder protocols allowed, all encoder protocols allowed for wake filtering, RC6 MCE as the default map, and open/close/wakeup callbacks.
- When opened, CIR RX/TX and interrupts are enabled; when closed, interrupts, FIFOs, and the logical device are disabled.
- IRQ reads status and enabled masks, rejects unrelated shared IRQs, acknowledges status, handles overrun or FIFO/packet-end data, and pushes raw samples to rc-core.
- Suspend disables active CIR users and enables wake; resume reinitializes registers and re-enables CIR if users remain; shutdown leaves wake enabled.

## Dependencies
- The included Nuvoton CIR header supplies the register definitions, buffer constants, debug macros, chip IDs, and private device type referenced by this source file.
- PNP core, port I/O, IRQ, spinlock, sysfs device attributes, and rc-core raw/wakeup filter APIs.
- IR raw encoders for converting wake scancode filters to pulse/space byte sequences.

## Integration Points
- The driver appears as a PNP driver for `WEC0530`/`NTN0530` and registers a host-bus rc-core device.
- Default keymap is `RC_MAP_RC6_MCE`, matching common MCE-compatible CIR remotes.
- `wakeup_data` sysfs exposes wake FIFO contents, while rc-core wake filtering programs the same hardware path for system wake.
- LIRC and rc-core decoders consume the raw receive events emitted from the CIR FIFO.

## Risks
- The hardware has separate CIR and wake logical devices with small FIFOs; register sequencing and mode bits are fragile.
- IRQ is shared and some chips generate spurious all-ones status during disable, so status/mask checks must remain conservative.
- Wake filter generation truncates or skips trailing samples for tolerance; changes can make wake-on-IR unreliable.
- The driver uses fixed 50 us sampling and compile-time trigger levels, limiting flexibility and making timing regressions visible in decoding.

## Test/Build Signals
- Build coverage requires PNP, rc-core, and Nuvoton CIR driver compilation.
- Runtime validation should check chip detection, PNP resource claiming, open/close enablement, raw receive decoding, FIFO overrun handling, `wakeup_data`, wake filter programming, suspend/resume, and shutdown wake.
- The `debug` module parameter exposes register dumps and FIFO contents for bring-up and regression triage.
