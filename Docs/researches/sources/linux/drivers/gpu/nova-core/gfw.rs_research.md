# Research: sources/linux/drivers/gpu/nova-core/gfw.rs

## Purpose
This file waits for GPU firmware/devinit completion before Nova Core performs substantial hardware initialization. It treats GFW boot completion as a prerequisite for using most of the GPU.

## Important APIs and Data Structures
The exported internal API is `wait_gfw_boot_completion(bar: &Bar0) -> Result`. It polls `NV_PGC6_AON_SECURE_SCRATCH_GROUP_05_PRIV_LEVEL_MASK` and `NV_PGC6_AON_SECURE_SCRATCH_GROUP_05_0_GFW_BOOT`.

## Control Flow
The function repeatedly checks that FWSEC lowered scratch register protection to CPU-readable level and that the GFW boot-completed bit is set. It polls every millisecond for up to four seconds, returning success once both conditions hold.

## Dependencies
It depends on `Bar0` MMIO access, generated register wrappers in `regs`, kernel `read_poll_timeout`, and kernel time `Delta`.

## Integration Points
`Gpu::new()` calls this very early after reading the GPU spec and before sysmem flush page registration, Falcon construction, and GSP boot. It prevents subsequent initialization from racing firmware-driven devinit.

## Risks
If firmware never drops privilege or never sets completion, probe fails after the timeout. The four-second timeout is arbitrary but intentionally large. Reading the boot status before protection is lowered would be unsafe; the function avoids that by combining the mask check with the status read.

## Test/Build Signals
Runtime signals are successful probe past the GFW wait and `GFW boot did not complete` errors when hardware or firmware is stuck. Build coverage verifies generated register names and poll API usage.
