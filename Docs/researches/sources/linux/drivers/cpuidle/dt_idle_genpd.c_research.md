# Research: sources/linux/drivers/cpuidle/dt_idle_genpd.c

## Purpose
Provides helper code for building generic PM domains for CPU idle from DT-described domain idle states and power-domain topology.

## Important APIs/Data Structures
- `dt_idle_pd_alloc()`, `dt_idle_pd_free()`: allocate/free a `generic_pm_domain` plus DT-derived `genpd_power_state` array.
- `dt_idle_pd_init_topology()`, `dt_idle_pd_remove_topology()`: link or unlink parent/child CPU PM domains using `power-domains` phandles.
- `dt_idle_attach_cpu()`, `dt_idle_detach_cpu()`: attach a CPU device to a named PM domain and configure runtime PM/syscore behavior.

## Control Flow
Allocation parses generic idle states via `of_genpd_parse_idle_states()`, then attaches driver-specific state data by calling the supplied `parse_state()` callback for each state node. Topology helpers iterate child nodes and add or remove subdomain relationships. CPU attachment binds `get_cpu_device(cpu)` to a named PM domain, marks the resulting device IRQ-safe, optionally runtime-resumes it if the CPU is online, and marks it as a syscore device.

## Dependencies
Depends on OF, generic PM domain APIs, runtime PM, device core helpers, and the DT idle-state binding representation consumed by `of_genpd_parse_idle_states()`.

## Integration Points
Used by cpuidle drivers that want CPU-domain hierarchy, notably the RISC-V SBI driver in this subset. The parser callback bridge lets platform code attach firmware-specific suspend-state encoding to otherwise generic genpd states.

## Risks
The code allocates per-state `u32` payload buffers and relies on every unwind path freeing them correctly. `dt_idle_pd_alloc()` rewrites `pd->name` with `kbasename()`, which is efficient but ties ownership to the original allocated string layout. Topology creation assumes valid DT phandles and can partially succeed before a later failure.

## Test/Build Signals
Only active when `CONFIG_DT_IDLE_GENPD` is enabled; the header supplies stubs otherwise. Runtime validation should cover state parsing, subdomain creation, CPU online/offline attachment, and clean removal.
