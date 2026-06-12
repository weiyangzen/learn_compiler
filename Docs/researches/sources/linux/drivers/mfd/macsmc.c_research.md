# Research: sources/linux/drivers/mfd/macsmc.c

## Purpose
`macsmc.c` is the Apple Silicon SMC MFD core. It talks to SMC firmware through Apple RTKit, provides exported key read/write APIs, handles notifications, and registers SMC child devices for input, power, GPIO, hwmon, reboot, and RTC.

## Important APIs/Data Structures
The file defines SMC message encodings, shared memory sizing, and `apple_smc_devs`. Exported APIs include `apple_smc_read()`, `apple_smc_write()`, `apple_smc_rw()`, `apple_smc_get_key_by_index()`, `apple_smc_get_key_info()`, `apple_smc_enter_atomic()`, and `apple_smc_write_atomic()`. RTKit callbacks are grouped in `apple_smc_rtkit_ops`.

## Control Flow
Probe maps the SRAM resource, initializes and wakes RTKit, starts the SMC endpoint, sends an initialize message, waits for shared-memory setup, initializes notifier state, reads the SMC key count, enables notifications, and registers child devices. Normal commands serialize on a mutex, send an RTKit mailbox message, wait for completion, verify message IDs and result codes, and copy data through inline return data or shared SRAM.

## Dependencies
The driver depends on Apple RTKit, MMIO shared memory, completions, notifier chains, MFD core, OF matching, and helper definitions from `<linux/mfd/macsmc.h>`.

## Integration Points
Child SMC drivers use the exported key APIs and notification chain. The reboot/shutdown path can enter atomic mode and use polling RTKit writes after normal sleeping paths are no longer safe.

## Risks
Command sequencing is sensitive to message IDs and completion timeouts. Atomic mode forbids normal commands and requires polling RTKit correctly. Shared memory bounds are validated against the SRAM resource, but protocol size is capped at 255 bytes.

## Test/Build Signals
Build requires Apple RTKit and MFD support. Runtime signals include RTKit wake/start success, initialization completion within 500 ms, valid key count read, notifications enabled, and child devices binding to SMC services.
