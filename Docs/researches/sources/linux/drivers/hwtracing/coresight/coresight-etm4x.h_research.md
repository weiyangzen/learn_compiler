# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm4x.h

## Purpose
Defines the ETMv4/ETE register map, feature bits, access helpers, and driver-private state used by the CoreSight ETM4x source driver. It is the shared contract for code that discovers ETM architecture capabilities, programs trace configuration registers, and preserves trace-unit state across power loss.

## Important APIs/data structures
Important definitions include the `TRC*` register offsets, `TRCIDR*` capability masks, `ETM_MODE_*` mode bits, `ETM_ARCH_VERSION()` helpers, and the `etm4x_*read*()` / `etm4x_*write*()` macros. `struct etmv4_config` stores the desired trace programming model, `struct etmv4_save_state` stores hardware state that must survive power transitions, and `struct etmv4_drvdata` combines clocks, MMIO or sysreg access, CPU affinity, discovered capabilities, trace ID state, active configuration, and implementation-defined feature bits.

## Control flow
The header does not register a device by itself. Runtime code includes it, discovers architecture data from `TRCDEVARCH` and ID registers, fills `etmv4_drvdata`, updates `etmv4_config`, then uses the access macros to program either MMIO registers or system-register-backed ETE/ETM registers. Constant-offset sysreg accesses expand into direct `read_sysreg_s()` / `write_sysreg_s()` cases, while dynamic offsets call `etm4x_sysreg_read()` or `etm4x_sysreg_write()`.

## Dependencies
Depends on `asm/local.h`, `asm/sysreg.h`, bitfield helpers, spinlocks, Linux integer types, and `coresight-priv.h` for common CoreSight helpers such as `BMVAL()` and generic exclusion mode bits.

## Integration points
Consumed by ETM4x core and sysfs implementation files, and by any feature/configuration code that must reason about ETMv4 register programming. It exposes `coresight_etmv4_groups`, `etm4_config_trace_mode()`, `etm4x_sysreg_read()`, `etm4x_sysreg_write()`, and `etm4_release_trace_id()` for other ETM implementation units.

## Risks
The register lists encode architectural assumptions; missing a register in the MMIO/sysreg case lists can make save/restore or sysreg access incomplete. Pair resource selector 0 is architecturally invalid and guarded, but callers still need to choose valid indices. The driver uses `TRCDEVARCH` rather than `TRCIDR1` for probe-time architecture decisions because trace registers may be inaccessible when the trace power domain is off.

## Test/build signals
Compile coverage comes from ETM4x/ETE driver builds. Runtime signals include successful ETM probe, correct sysreg-vs-MMIO access selection, valid trace IDs, and working sysfs/perf trace sessions on ETMv4 and ETE hardware.
