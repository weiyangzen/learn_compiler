# Research: sources/linux/drivers/of/cpu.c

## Purpose
`cpu.c` maps Device Tree CPU nodes to Linux logical CPUs and exposes helpers for CPU hardware IDs, CPU node lookup, reverse lookup, and CPU idle-state phandle resolution.

## Important APIs/Data Structures
- `of_get_cpu_hwid()` reads the `reg` entry for a CPU node and selected hardware thread.
- `arch_match_cpu_phys_id()` and `arch_find_n_match_cpu_physical_id()` are weak architecture-overridable matching hooks.
- `of_get_cpu_node()` returns the OF CPU node for a logical CPU, optionally reporting the local thread index.
- `of_cpu_device_node_get()` prefers the registered CPU device's `of_node` and falls back to searching the DT.
- `of_cpu_node_to_id()` finds the logical CPU number corresponding to a CPU node.
- `of_get_cpu_state_node()` resolves idle-state nodes from either power-domain or CPU-local bindings.

## Control Flow
CPU lookup iterates `for_each_of_cpu_node()` and uses architecture matching to compare logical CPU IDs with hardware identifiers encoded in DT. The default path reads `reg`; PowerPC can first try `ibm,ppc-interrupt-server#s`. `of_get_cpu_hwid()` calculates the address-cell width with `of_n_addr_cells()`, verifies the selected thread entry fits inside the property, and returns `~0ULL` on failure.

`of_cpu_device_node_get()` checks `get_cpu_device(cpu)`. If the CPU device is available, it returns a referenced copy of `cpu_dev->of_node`; otherwise it performs the full DT scan. `of_cpu_node_to_id()` loops all possible CPUs, compares node pointers, and drops each temporary reference. Idle-state lookup first tries hierarchical `power-domains` plus `domain-idle-states`; if that path has no match it falls back to `cpu-idle-states`.

## Dependencies
The file depends on `linux/cpu.h`, `linux/of.h`, and core OF helpers from `base.c` such as `of_n_addr_cells()`, `of_get_property()`, `of_read_number()`, `for_each_of_cpu_node()`, `of_parse_phandle_with_args()`, and `of_parse_phandle()`.

## Integration Points
SMP bring-up, CPU device registration, topology, cpuidle, and power-management code use these helpers to connect logical CPUs to firmware descriptions. Architectures can override the weak match functions when logical CPU numbering does not match low 32 bits of the DT physical ID.

## Risks
The default `arch_match_cpu_phys_id()` is only suitable for simple numbering schemes. Incorrect address-cell counts or malformed `reg` lengths return no match, which can leave CPU devices without OF nodes. `of_cpu_node_to_id()` compares pointer identity, so callers must pass the canonical live-tree node. Idle-state lookup must release the power-domain node before returning or falling back; this file handles that explicitly.

## Test/Build Signals
There is no direct KUnit suite in this file. Build coverage depends on OF CPU and cpuidle users. Runtime failures typically appear as missing CPU `of_node` links, inability to find idle-state nodes, or architecture-specific CPU matching problems during boot.
