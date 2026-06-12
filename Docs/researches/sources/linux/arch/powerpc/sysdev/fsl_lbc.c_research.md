# Research: sources/linux/arch/powerpc/sysdev/fsl_lbc.c

## Purpose
Provides controller-level support for the Freescale Local Bus Controller and UPM engines, including address translation helpers, UPM pattern execution, controller probe/IRQ handling, and suspend-time register save/restore.

## Important APIs/Data Structures
Global exported state is `fsl_lbc_ctrl_dev`. Exported APIs are `fsl_lbc_addr()`, `fsl_lbc_find()`, `fsl_upm_find()`, and `fsl_upm_run_pattern()`. The controller logic uses `struct fsl_lbc_ctrl`, controller MMIO registers, a global lock `fsl_lbc_lock`, and a waitqueue for IRQ-driven completion/error reporting.

## Control Flow
`fsl_lbc_init()` registers syscore PM hooks when enabled and then the platform driver. `fsl_lbc_ctrl_probe()` allocates the singleton controller object, maps registers, maps one or two IRQs, initializes controller event/timeout registers, installs the IRQ handler, and enables event interrupts. Runtime helper calls use the singleton to locate banks and derive UPM metadata from BR/MSEL/PS fields. `fsl_upm_run_pattern()` serializes access, writes `MAR`, and performs a dummy write of the correct width to trigger the programmed pattern. The IRQ handler snapshots `LTESR`, clears/error-acks it, logs specific failure classes, stores status, and wakes waiters for FCM/parity/command-complete events. Suspend/resume copy the full register block to/from heap memory.

## Dependencies
Depends on Freescale local-bus register definitions, OF address/IRQ mapping, syscore PM hooks, and platform driver infrastructure.

## Integration Points
Shared by local-bus clients such as NAND/FCM drivers and any code that needs UPM pattern execution. Also plugs into global suspend/resume through syscore registration.

## Risks
The singleton design assumes one active controller. IRQ handling is both error reporting and completion signaling, so changes to `LTESR` processing can break waiting clients. Register restore is a raw block copy and assumes the structure layout exactly matches hardware state worth preserving.

## Test/Build Signals
Built under `CONFIG_FSL_LBC`. Runtime success includes controller probe, usable UPM lookup/pattern execution, and expected wakeups on command-complete events. Failure signs are missing resources, IRQ request failures, or local bus error logs from `LTESR`.
