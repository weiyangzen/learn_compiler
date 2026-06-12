# Research: sources/linux/arch/sparc/kernel/apc.c

## Purpose
Implements the APC platform driver and misc device that expose APC power-management controls on SPARCstation-class hardware.

## Important APIs/Data Structures
- `apc_setup()` parses `apc=noidle` from the kernel command line.
- `apc_swift_idle()` is the CPU idle callback that writes `APC_IDLE_ON` to the idle register.
- `apc_ioctl()` implements the userspace ioctl contract defined in `uapi/asm/apc.h`.
- `apc_probe()` maps registers, registers the misc device, and optionally installs `sparc_idle`.
- `apc_init()` registers the platform driver via `__initcall`.

## Control Flow
Boot-time flow may parse `apc=` options first. When the OF platform driver matches a `power-management` node, `apc_probe()` ioremaps the APC registers, registers `/dev/apc`, and hooks the architecture idle callback unless disabled. Userspace control flow is straightforward: open/release are no-ops, while ioctl handlers read/write fan, convenience-power, and bit-port registers with basic masking.

## Dependencies
Depends on OF/platform-device infrastructure, miscdevice registration, SBUS register accessors, `<asm/apc.h>` UAPI constants, and the SPARC global `sparc_idle` hook.

## Integration Points
Bridges firmware-described APC hardware into both kernel power-idle handling and a userspace miscdevice. It also optionally toggles AUXIO LED bits in the debug build.

## Risks
Hardware-facing byte writes are lightly validated. Installing `sparc_idle` changes global CPU idle behavior, and the command-line escape hatch exists because some prototype systems crash with APC idle support. Userspace bit-port control also inherits the platform-specific hazard described in the UAPI header.

## Test/Build Signals
Build signal is `apc.o` being enabled by `CONFIG_SUN_PM` in the Makefile. Runtime signals are successful platform-driver probe, misc registration, and optional idle-handler activation.
