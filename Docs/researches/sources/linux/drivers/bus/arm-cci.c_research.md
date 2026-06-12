# Research: sources/linux/drivers/bus/arm-cci.c
## Purpose
This file implements support for ARM Cache Coherent Interconnect hardware, especially CCI-400 and related PMU-facing variants. It discovers the interconnect from device tree, exposes helpers for mapping CPUs/devices to CCI ports, and provides low-level enable/disable paths used during CPU cluster power management when coherency must be explicitly toggled.

## Important APIs/Data Structures
Global state centers on `cci_ctrl_base`, `cci_ctrl_phys`, the `ports` array of `struct cci_ace_port`, and the `cpu_port[]` cache that maps Linux CPU IDs to port indices and MPIDR values. `struct cci_nb_ports` describes how many ACE and ACE-Lite ports a given CCI variant exposes.

Exported interfaces include `cci_ace_get_port()`, `cci_disable_port_by_cpu()`, `__cci_control_port_by_device()`, `__cci_control_port_by_index()`, and `cci_probed()`. The delicate assembly helper `cci_enable_port_for_self()` enables the current CPU's CCI port before the MMU and stack are fully available.

## Control Flow
Initialization begins with `early_initcall(cci_init)`, which serializes `cci_probe()` behind `cci_init_status`. `cci_probe()` finds a matching DT node, maps the controller registers, and then `cci_probe_ports()` walks child `arm,cci-400-ctrl-if` nodes to map each ACE or ACE-Lite interface and cache CPU-to-port associations in `cci_ace_init_ports()`.

Once the CCI core is probed, `core_initcall(cci_platform_init)` registers a platform driver that populates child devices such as PMUs below the CCI node. Runtime users query ports via `cci_ace_get_port()` or device-node helpers, and low-level power code toggles coherency with `cci_port_control()` or the special assembly path for the booting CPU.

`cci_port_control()` itself writes the port control register and busy-waits for the controller status bit to clear. That polling behavior is intentional because these helpers may run in fragile low-power contexts where sleeping or ordinary locking is unsafe.

## Dependencies
The file depends on OF discovery, ioremap/I/O accessors, ARM-specific cache flush and MPIDR helpers, platform-device population, and architecture configuration such as `CONFIG_ARM_CCI400_PORT_CTRL`. The exported low-level control functions are intended to be called by platform power-management code rather than by generic drivers.

## Integration Points
It binds to device-tree compatible strings such as `"arm,cci-400"`, and optionally `"arm,cci-500"`/`"arm,cci-550"` depending on configuration. It also populates PMU child devices through `arm_cci_auxdata`, letting other drivers share the already discovered controller base.

Within the kernel, it serves as an infrastructure provider: platform suspend/resume and CPU power-up/down paths use its exported helpers to enter or exit coherent operation safely.

## Risks
This file operates in extremely constrained contexts. The assembly enable path runs before the MMU and stack are fully available, while the disable path may execute with caches disabled. Small changes to data layout, address assumptions, or polling behavior can therefore break boot or CPU hotplug in ways that are difficult to debug.

Global state is also initialized once and assumed immutable. Incorrect DT descriptions, missing `cci-control-port` phandles, or unexpected port counts will either leave CPUs unmapped or cause warnings that may only surface on specific cluster topologies.

## Test/Build Signals
Build signals are the early/core initcalls, exported symbols, and DT matches. Runtime signals include the `ARM CCI driver probed` log and warnings for missing CPU device nodes or unmatched ports. Functional validation usually comes indirectly from CPU cluster power management, coherency-sensitive boot paths, and PMU child-device population succeeding without hangs.
