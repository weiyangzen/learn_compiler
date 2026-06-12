# Research: sources/linux/drivers/char/sonypi.c

## Purpose
Legacy Sony VAIO programmable I/O driver providing hotkey/event delivery, misc-device access to firmware-managed settings, optional input-device reporting, camera control hooks, and suspend/resume integration.

## Important APIs/Data Structures
- Global `sonypi_device`: central runtime state (FIFO, locks, I/O ports, IRQ, model, PCI device, input devices, Bluetooth/camera state).
- Embedded-controller access: `sonypi_ec_read()`, `sonypi_ec_write()`, `ec_read16()`.
- Event path: `sonypi_irq()`, `sonypi_report_input_event()`, `sonypi_misc_read()`, `sonypi_misc_poll()`, `sonypi_misc_fasync()`.
- Control path: `sonypi_misc_ioctl()` for brightness, battery, Bluetooth, fan, and temperature queries/updates.
- Setup helpers: `sonypi_setup_ioports()`, `sonypi_setup_irq()`, `sonypi_create_input_devices()`, `sonypi_enable()`, `sonypi_disable()`.

## Control Flow
- `sonypi_init()` first checks DMI for Sony VAIO systems, registers the platform driver, creates a synthetic platform device, and optionally registers an ACPI companion driver.
- `sonypi_probe()` allocates FIFOs, detects model type from PCI devices, selects candidate I/O ports and IRQ maps, reserves an I/O range, requests a shared IRQ, registers the misc device, optionally creates input devices and an input FIFO, and finally enables the hardware event source.
- IRQ handling reads event bytes from the configured ports, decodes them through model-specific event tables, optionally reports into the input subsystem, pushes the event byte into the misc FIFO, wakes readers, and signals async listeners.
- The misc device keeps a byte FIFO of decoded events and exposes ioctl-based EC controls under a mutex.
- Remove/shutdown/suspend paths disable event generation, synchronize with IRQ/workqueue activity, tear down input devices/FIFOs, release the misc device, IRQ, I/O ports, and PCI reference.

## Dependencies
- Depends on DMI, PCI, optional ACPI, ISA-style I/O ports, the input subsystem, kfifo, workqueues, and various Sony-specific tables/macros from `linux/sonypi.h`.
- Strongly tied to model-specific firmware behavior and port/IRQ layouts.

## Integration Points
- User ABI is `/dev/sonypi` plus ioctl commands defined in `linux/sonypi.h`.
- Optional input integration publishes VAIO hotkeys and jogdial events as input devices.
- ACPI integration records the Sony hotkey ACPI device when present, but the file itself warns users to prefer `sony-laptop`.

## Risks
- This is a hardware-quirk-heavy legacy driver with many model-specific tables and undocumented firmware interactions.
- The probe path intentionally races only loosely with `sony-laptop` by probing port availability, so coexistence issues are possible.
- Event decoding relies on fixed lookup tables; unknown events are ignored after logging, which can hide unsupported hardware behavior.

## Test/Build Signals
- Registered by `module_init(sonypi_init)`.
- Multiple module parameters (`minor`, `verbose`, `fnkeyinit`, `camera`, `compat`, `mask`, `useinput`, `check_ioport`) strongly influence runtime behavior.
- No dedicated tests are present; the in-file deprecation warning and large cleanup paths are the strongest maintenance signals.
