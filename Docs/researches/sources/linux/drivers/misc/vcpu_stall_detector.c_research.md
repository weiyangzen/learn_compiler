# Research: sources/linux/drivers/misc/vcpu_stall_detector.c

## Purpose
`vcpu_stall_detector.c` drives a virtual watchdog-style device that detects stalled vCPUs. It programs per-vCPU MMIO counters, refreshes them with per-CPU high-resolution timers, and panics the guest if the device signals a stall IRQ.

## Important APIs/Data Structures
`struct vcpu_stall_detect_config` stores global MMIO base, clock frequency, timeout, optional PPI IRQ, platform device, and CPU hotplug state. `struct vcpu_stall_priv` stores a per-CPU hrtimer and initialization flag. The `vcpu_stall_reg_write()` macro writes per-vCPU register windows.

## Control Flow
Probe allocates per-CPU state, maps the MMIO resource, reads optional `clock-frequency` and `timeout-sec` properties with range checks, optionally requests a percpu IRQ, and installs dynamic CPU hotplug callbacks. When each CPU comes online, the driver programs frequency and load count, enables the detector, initializes the hrtimer, and starts periodic refresh at half the timeout. The timer reloads the counter and re-arms itself. CPU offline cancels the timer and disables that CPU's detector. The IRQ handler panics with `"vCPU stall detector"`.

## Dependencies
The driver depends on platform devices, OF matching for `"qemu,vcpu-stall-detector"`, MMIO mapping, per-CPU allocation, hrtimers, CPU hotplug state, optional percpu IRQs, and panic/NMI infrastructure.

## Integration Points
It is intended for virtual platforms exposing the QEMU-compatible stall detector MMIO layout. Device-tree properties tune clock and timeout. CPU hotplug integration ensures every online CPU has a refreshed counter, while the optional PPI IRQ connects hardware stall detection to a guest panic.

## Risks
`start_stall_detector_cpu()` uses `this_cpu_ptr()` rather than `per_cpu_ptr(..., cpu)`, relying on CPU hotplug callback execution context matching the target CPU. The register macro performs byte arithmetic on a `void __iomem *`, which is accepted by kernel extensions but is type-sensitive. Probe stores global singleton state, so multiple devices are not supported. The IRQ handler unconditionally panics.

## Test/Build Signals
Build requires OF, platform, hrtimer, CPU hotplug, and percpu support. Runtime tests should verify default and property-derived timing, out-of-range fallback warnings, per-CPU register programming on hotplug, timer reload writes at half-timeout, optional percpu IRQ request/free, and intentional panic when the virtual device raises an interrupt.
