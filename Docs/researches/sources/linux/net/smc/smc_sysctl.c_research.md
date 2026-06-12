# Research: sources/linux/net/smc/smc_sysctl.c

## Purpose

`smc_sysctl.c` implements the per-network-namespace `/proc/sys/net/smc` sysctl interface. It exposes tunables for SMC autocorking, buffer sizes, SMC-R buffer type, link-group limits, handshake limiting, work-request limits, testlink timing, and optional handshake-control BPF selection.

## Important APIs and Data Structures

- `smc_table[]` is the template sysctl table.
- `smc_sysctl_net_init()` registers a namespace's sysctl table and initializes default values in `net->smc`.
- `smc_sysctl_net_exit()` unregisters and frees namespace-specific table storage.
- Optional `proc_smc_hs_ctrl()` and `smc_net_replace_smc_hs_ctrl()` manage the `hs_ctrl` sysctl when `CONFIG_SMC_HS_CTRL_BPF` is enabled.
- Min/max globals enforce limits for send/receive buffers, links per link group, connections per link group, and SMC-R WR counts.

## Control Flow

For `init_net`, the static `smc_table` is registered directly. For other namespaces, the table is duplicated and each `data` pointer is relocated by the offset between that namespace and `init_net`, so each sysctl points at the namespace-local `net->smc` field. Defaults are then written after registration.

The optional BPF handshake-control path reads the current controller name under RCU, accepts a new name through `proc_dostring()`, resolves it to a registered controller, obtains its module reference, atomically swaps the pointer, and releases the previous controller. New namespaces can inherit the init namespace controller only if the controller is marked inheritable.

## Dependencies

The file depends on `CONFIG_SYSCTL`, net namespace registration, SMC core constants, LLC default timing, optional SMC handshake-control BPF infrastructure, RCU pointer handling, BPF module reference helpers, and standard proc sysctl handlers.

## Integration Points

SMC namespace initialization calls `smc_sysctl_net_init()`, and teardown calls `smc_sysctl_net_exit()`. TX corking reads `sysctl_autocorking_size`; buffer allocation and link-group management read memory, WR, connection, and link limits; handshake paths read `limit_smc_hs` and optional `hs_ctrl`.

## Risks

The namespace table relocation depends on every sysctl `data` pointer initially referencing a field in `init_net.smc`; adding entries outside that pattern would break non-init namespaces. Some handlers use min/max types that must match the pointed data type. The optional BPF controller path must preserve module references and RCU safety across namespace inheritance and sysctl writes.

## Test and Build Signals

Build signals include `CONFIG_SYSCTL=y`, `CONFIG_SYSCTL=n` fallback coverage through the header, and optional `CONFIG_SMC_HS_CTRL_BPF`. Runtime tests should read and write each sysctl, verify min/max rejection, confirm per-netns isolation, validate default values, and confirm controller module references are acquired/released when changing `hs_ctrl`.
