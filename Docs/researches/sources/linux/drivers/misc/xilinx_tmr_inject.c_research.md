# Research: sources/linux/drivers/misc/xilinx_tmr_inject.c

## Purpose
Implements the Xilinx TMR Inject platform driver for MicroBlaze TMR fault injection. It configures the inject IP, exposes a debugfs write trigger, and uses the MicroBlaze manager assembly interface to inject an error for recovery-path testing.

## Important APIs/Data Structures
- `struct xtmr_inject_dev` stores the mapped register base and the device-tree `xlnx,magic` configuration value.
- `inject_fault` and the `inject_request` module parameter use the generic fault-injection framework to configure injection behavior.
- `xtmr_inject_set()` is the debugfs write callback; accepting value `1` calls `xmb_inject_err()`.
- `xtmr_inject_init()` writes the control, address-inject, and instruction-inject registers.

## Control Flow
`xtmr_inject_probe()` allocates driver data, maps the register resource, reads and bounds-checks `xlnx,magic`, programs the hardware enable/control values, creates debugfs entries, and stores platform data. The debugfs tree is rooted at `xtmr_inject`; under the fault attribute directory it creates a writable `inject_fault` file. A write of `1` triggers `xmb_inject_err()`, while other values fail with `-EINVAL`. Remove recursively deletes the debugfs tree.

## Dependencies
Depends on platform devices, OF property parsing, MMIO accessors, debugfs, generic fault injection, and `asm/xilinx_mb_manager.h` for `xmb_inject_err()` and MicroBlaze error-injection constants.

## Integration Points
Matches device tree compatible `xlnx,tmr-inject-1.0`. The runtime interface is debugfs rather than a character device or sysfs. It is intended to work with the TMR manager/break handler path that observes and recovers from injected errors.

## Risks
The debugfs root is global, so multiple hardware instances would collide and removal ordering would be ambiguous. Injection is powerful and intentionally faults the processor subsystem; it should be enabled only in controlled test environments. The driver assumes the `xlnx,magic` value matches hardware configuration and only validates that it fits in 8 bits.

## Test/Build Signals
Build requires the MicroBlaze manager header, debugfs, fault-injection support, and platform/OF infrastructure. Runtime signals are a successful probe, presence of `debugfs/xtmr_inject/.../inject_fault`, correct control-register programming, `echo 1` causing an injected fault, and clean debugfs removal on unbind.
