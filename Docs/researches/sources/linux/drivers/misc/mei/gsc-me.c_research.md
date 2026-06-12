# Research: sources/linux/drivers/misc/mei/gsc-me.c

## Purpose
This auxiliary transport driver instantiates an MEI device for Intel Graphics System Controller devices exposed by graphics drivers.

## Important APIs/Data Structures
It consumes `struct mei_aux_device`, initializes a `struct mei_device` with `mei_me_dev_init()`, and configures `struct mei_me_hw`. It handles BAR mapping, IRQ or polling mode, firmware status reads at an offset, external operation memory registers, runtime PM, and PXP mode initialization.

## Control Flow
Probe maps the auxiliary BAR, records IRQ and firmware-status callback, optionally programs external operation memory and sets PXP init mode, then either starts a polling kernel thread or requests a threaded IRQ. It registers the MEI device, starts firmware initialization, enables runtime PM with autosuspend, and tolerates handshake failure enough to expose status. Remove stops MEI, stops polling if used, disables PM/interrupts, frees IRQ, and deregisters. System and runtime PM callbacks stop/restart or gate polling activity.

## Dependencies
It depends on the auxiliary bus, `linux/mei_aux.h`, MEI ME hardware helpers, threaded IRQs, kthreads, runtime PM, and trace hooks.

## Integration Points
It binds to auxiliary names `i915.mei-gsc`, `i915.mei-gscfi`, and `xe.mei-gscfi`. Once registered, the normal MEI core and client bus enumerate firmware clients above this transport.

## Risks
Probe must handle both polling and IRQ modes. Runtime suspend only succeeds when writes are idle. External operation memory must be restored on resume for PXP/GSC flows.

## Test/Build Signals
Successful probe creates an MEI device under a graphics auxiliary device. Logs may warn on firmware init failure while still exposing status registers. Suspend/resume should restart MEI and timer work.
