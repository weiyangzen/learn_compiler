# Research: sources/linux/include/xen/interface/xen-mca.h

## Purpose
`xen-mca.h` defines the x86 Xen machine-check architecture ABI for Dom0 error-log fetch/acknowledge, domain notification, CPU machine-check metadata, injection controls, and Linux-compatible MCE log structures.

## Important APIs/data structures
- `XEN_MCA_INTERFACE_VERSION` and `struct xen_mc` wrap MCA commands.
- `mcinfo_common`, `mcinfo_global`, `mcinfo_bank`, `mcinfo_extended`, and `mcinfo_recovery` form typed records inside `struct mc_info`.
- `x86_mcinfo_first`, `x86_mcinfo_next`, and `x86_mcinfo_lookup` iterate typed records.
- Commands include `XEN_MC_fetch`, `notifydomain`, `physcpuinfo`, `msrinject`, and `mceinject`.
- `struct xen_mce` and `struct xen_mce_log` expose a userspace mcelog-compatible record format.

## Control flow
Dom0 receives the MCA virtual IRQ, fetches urgent or nonurgent records with `XEN_MC_fetch`, processes the returned `mc_info` entries, and acknowledges by sending the returned `fetch_id` with `XEN_MC_ACK`. Notification and injection commands use the same `xen_mc` wrapper with different union members.

## Dependencies
This header depends on x86 Xen hypercall numbering, `VIRQ_ARCH_0`, guest handles, Linux integer aliases such as `__u64`, and ioctl encoding for MCE log queries.

## Integration points
It connects Xen machine-check handling to Linux EDAC/MCE reporting, Dom0 policy, CPU offlining/page offlining decisions, and diagnostic tools that parse `MACHINECHECK` logs.

## Risks
Record iteration trusts `common.size`; malformed sizes would miswalk the buffer if not validated by producers/consumers. `xen_mce` layout is shared with userspace, so fields must only be appended. Injection commands are diagnostic and privileged.

## Test/build signals
Build coverage comes from x86 Xen MCA/MCE code. Runtime signals include VIRQ delivery, successful fetch/ack cycles, populated `mc_info` entries, and mcelog-compatible records with `finished` set.
