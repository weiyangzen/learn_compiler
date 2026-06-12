# Research: sources/linux/arch/powerpc/platforms/pseries/lparcfg.c

## Purpose
Implements `/proc/powerpc/lparcfg`, the user-visible partition configuration report for pSeries. It gathers processor, memory, CMO, dispatch, entitlement, LPAR naming, and system-parameter data, and also supports controlled writes to change selected CPU/memory entitlement settings.

## Important APIs/data structures
- Entry points: `lparcfg_open()`, `lparcfg_data()`, `lparcfg_write()`, `lparcfg_init()`.
- Hypervisor parsing helpers: `struct hvcall_ppp_data`, `h_get_ppp()`, `h_pic()`, `parse_ppp_data()`, `parse_mpp_data()`, `parse_mpp_x_data()`.
- Name/system parameter helpers: `read_rtas_lpar_name()`, `read_dt_lpar_name()`, `parse_system_parameter_string()`.
- Update helpers: `update_ppp()`, `update_mpp()`.
- Proc registration object: `lparcfg_proc_ops`.

## Control flow
- Reads go through `single_open()` into `lparcfg_data()`, which prints static machine identifiers first and then delegates to `pseries_lparcfg_data()`.
- `pseries_lparcfg_data()` determines potential/active processor counts and branches on `FW_FEATURE_SPLPAR`:
  - SPLPAR: emit current partition name, parse RTAS system-parameter strings, processor performance parameters, memory performance parameters, CMO stats, dispatch stats, PURR, and TBR.
  - Non-SPLPAR: synthesize simpler capacity fields from active/potential processor counts.
- Common output then includes affinity/GPCI data, active/potential processor counts, shared-processor mode, SLB size for hash MMU, energy-management parameters, max memory, and security flavor.
- Writes accept `name=value` strings and support four tunables:
  - `partition_entitled_capacity`
  - `capacity_weight`
  - `entitled_memory`
  - `entitled_memory_weight`
- Write handling parses the numeric value, calls `update_ppp()` or `update_mpp()`, translates hypervisor return codes to errno, and triggers `pseries_vas_dlpar_cpu()` after CPU entitlement changes to refresh VAS resources.
- Init creates the proc entry and snapshots `boot_pool_idle_time` with `H_PIC` for later lparstat-style delta reporting.

## Dependencies
- Hypervisor calls `H_GET_PPP`, `H_SET_PPP`, `H_GET_MPP`, `H_SET_MPP`, `H_GET_EM_PARMS`, `H_GET_PERF_COUNTER_INFO`, and `H_PIC`.
- RTAS/system parameter helpers from `papr-sysparm`.
- Device-tree properties such as `ibm,partition-no`, `ibm,partition-name`, and `ibm,lrdr-capacity`.
- CMO/VIO/VAS support and `drmem_info` for memory figures.

## Integration points
- User-space tooling reads `/proc/powerpc/lparcfg` for partition statistics and writes it to request entitlement updates.
- Reuses `h_get_mpp()`/`h_get_mpp_x()` from `lpar.c`.
- Hooks into VAS reconfiguration after CPU entitlement changes.
- Uses RTAS first for partition naming, with device tree as fallback for environments like QEMU.

## Risks
- Output format is a longstanding user-space ABI of keyword/value pairs; renaming or removing fields would break tools.
- `lparcfg_write()` performs privileged hypervisor updates from a procfs write path, so parsing or return-code mistakes could misconfigure the partition.
- `parse_system_parameter_string()` does ad hoc string rewriting of firmware-provided keys and assumes the encoded buffer format remains stable.
- Some collected values are best-effort; failed hypervisor calls simply suppress fields, which can confuse consumers expecting them.

## Test/build signals
- Proc node creation at init is the main build/runtime signal.
- SPLPAR-specific fields only appear when firmware exposes the corresponding features.
- Successful `H_PIC` at init and on read affects correctness of pool idle reporting used by performance tools.
