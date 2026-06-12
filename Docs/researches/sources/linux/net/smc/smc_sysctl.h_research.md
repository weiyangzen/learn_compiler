# Research: sources/linux/net/smc/smc_sysctl.h

## Purpose

`smc_sysctl.h` declares SMC sysctl namespace lifecycle hooks and provides fallback initialization when sysctl support is not built.

## Important APIs and Data Structures

- With `CONFIG_SYSCTL`, `smc_sysctl_net_init()` and `smc_sysctl_net_exit()` are implemented in `smc_sysctl.c`.
- Without `CONFIG_SYSCTL`, inline `smc_sysctl_net_init()` initializes essential SMC defaults directly in `net->smc`.
- The fallback covers autocorking size, preferred SMC-R link and connection limits, and default SMC-R send/receive work-request counts.

## Control Flow

The conditional compilation block selects between real registration and no-sysctl defaults. In the no-sysctl path, init writes default values and returns success; exit is a no-op.

## Dependencies

The header depends on SMC constants from surrounding includes used by its includers, including `SMC_AUTOCORKING_DEFAULT_SIZE`, `SMC_LINKS_PER_LGR_MAX_PREFER`, `SMC_CONN_PER_LGR_PREFER`, `SMCR_MAX_SEND_WR_DEF`, and `SMCR_MAX_RECV_WR_DEF`.

## Integration Points

SMC per-net initialization calls these hooks regardless of sysctl configuration. Other SMC subsystems can then read the `net->smc` tunables without checking whether proc sysctl support exists.

## Risks

The fallback path must stay aligned with the defaults set by `smc_sysctl.c`. If new required tunables are added only to the sysctl implementation, builds without `CONFIG_SYSCTL` may leave namespace state uninitialized.

## Test and Build Signals

Build coverage should include both `CONFIG_SYSCTL=y` and `CONFIG_SYSCTL=n`. Runtime signals for the no-sysctl case are successful SMC namespace initialization and sane defaults for buffer/link/work-request behavior without `/proc/sys/net/smc`.
