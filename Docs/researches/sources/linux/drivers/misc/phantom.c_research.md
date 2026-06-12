# Research: sources/linux/drivers/misc/phantom.c

## Purpose
Provides a PCI character driver for Sensable Phantom haptic devices behind a PLX 9050 bridge, exposing register access, polling, and interrupt handling to a cooperating userspace library.

## Important APIs/Data Structures
`struct phantom_device` stores BAR mappings (`caddr`, `iaddr`, `oaddr`), open/status state, IRQ counter, wait queue, cdev, locks, and NOT_OH shadow registers. File operations implement open, release, ioctl/compat ioctl, and poll. Module init creates a `phantom` class, version attribute, character major, and PCI driver.

## Control Flow
Probe enables PCI, reserves a minor, requests regions, maps BAR0/BAR2/BAR3, initializes locks and cdev, disables IRQs, requests the shared IRQ, registers the cdev, and creates `/dev/phantomN`. Ioctls read/write single or multiple registers, control running state, and optionally enter NOT_OH mode. The ISR validates IRQ enable state, acknowledges device state, toggles output behavior in NOT_OH mode, increments the event counter, and wakes pollers. Release stops running state and clears NOT_OH.

## Dependencies
Depends on PCI, cdev/class infrastructure, wait queues, poll, uaccess/compat ioctl handling, I/O accessors, and Phantom UAPI definitions from `<linux/phantom.h>`.

## Integration Points
Userspace libraries issue register ioctls and poll for device events. The class-level `version` sysfs attribute exposes `PHANTOM_VERSION`.

## Risks
Only one opener is allowed per device; userspace must coordinate with that policy. Register writes are low-level and can change IRQ/running state directly. Minor tracking uses a global byte array protected by probe/remove sequencing rather than a dynamic allocator.

## Test/Build Signals
Build should create the Phantom PCI driver and character-device support. Runtime tests should verify node creation, single-open enforcement, ioctl register round-trips, poll wakeups from interrupts, suspend IRQ masking, and clean removal.
