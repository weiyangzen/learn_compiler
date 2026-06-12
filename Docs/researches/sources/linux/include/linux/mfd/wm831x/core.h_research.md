# Research: sources/linux/include/linux/mfd/wm831x/core.h

## Purpose
This header is the central WM831x MFD core interface, defining the register map, selected bitfields, parent-chip IDs, core state, and public register/initialization/IRQ/AuxADC APIs.

## Important APIs/data structures
The register list covers reset/revision, system power, watchdog, ON/reset/security, interrupts, RTC, touch, AuxADC, comparators, GPIOs, charger, LEDs/current sinks, DCDC/LDO regulators, power-good, clocks/FLL, unique IDs, OTP, and DBE data. `enum wm831x_parent` identifies WM8310/11/12 and WM8320/21/25/26 variants. `struct wm831x` holds locks, device, regmap, platform data, type, IRQ domain/masks, revision flags, GPIO update caches, AuxADC queue state, and security-key lock state. APIs cover register read/write/bulk/set-bits, lock/unlock, device init/suspend/shutdown, IRQ init/exit, and AuxADC init.

## Control flow
Core probe initializes regmap, identifies the parent type, sets revision flags, configures IRQ and AuxADC support, then exposes shared register access to child drivers. Protected registers are gated by security-key lock/unlock helpers.

## Dependencies
It includes completion, interrupt, IRQ domain, list, regmap, AuxADC, platform data, and OF headers.

## Integration points
Regulator, GPIO, RTC, charger, watchdog, clock/FLL, AuxADC, touch, IRQ, and MFD core users integrate through this state.

## Risks
Security-key locking can reject writes if misused. IRQ masks are cached separately from hardware, so suspend/resume and error paths must keep cache and hardware synchronized.

## Test/build signals
Build signals include all WM831x children resolving core APIs. Runtime signals include chip ID/revision detection, protected writes, IRQ masking/unmasking, AuxADC serialization, GPIO cache updates, and suspend/shutdown behavior.
