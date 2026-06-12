# Research: sources/linux/drivers/thunderbolt/debugfs.c

## Purpose
`debugfs.c` exposes Thunderbolt and USB4 diagnostic/debug controls under debugfs. It provides register dumps and optional writes for switches, ports, paths, counters, sideband registers, retimers, services, and USB4 lane margining. The file is intentionally hardware-facing and is used for inspection, manual diagnostics, and destructive test/control operations gated by debugfs configuration.

## Important APIs/Data Structures
- `tb_debugfs_root` is the root debugfs directory created as `thunderbolt`.
- `DEBUGFS_ATTR*` macros generate single-open file operations for show/write pairs.
- `struct sb_reg` describes readable/writable USB4 sideband registers and sizes; `port_sb_regs` and `retimer_sb_regs` define supported router/retimer sideband register sets.
- `validate_and_copy_from_user()` copies at most one page from userspace after basic validation.
- Register write helpers parse either short write input or the long readback format emitted by the show side.
- When `CONFIG_USB4_DEBUGFS_MARGINING` is enabled, `struct tb_margining` holds lane margining state, capabilities, results, selected lanes, BER contour, voltage/time settings, dwell time, software/hardware mode, and target device information.
- Public init/remove hooks are `tb_switch_debugfs_init/remove()`, `tb_xdomain_debugfs_init/remove()`, `tb_service_debugfs_init/remove()`, `tb_retimer_debugfs_init/remove()`, `tb_debugfs_init()`, and `tb_debugfs_exit()`.

## Control Flow
Module-level initialization creates the root directory. Switch initialization creates a per-switch directory with `regs`, optional DROM blob, and one directory per active port. Port directories expose `regs`, read-only `path`, optional `counters`, and USB4 `sb_regs`; switch, XDomain, and retimer initialization may also create margining controls. Service initialization creates a per-service directory for service-specific drivers such as DMA test.

Read paths take runtime PM references, lock `tb->lock`, read config or sideband registers through existing Thunderbolt/USB4 helpers, format a stable textual dump, then release the lock and runtime PM reference. Write paths are available only when `CONFIG_USB4_DEBUGFS_WRITE` enables them; they copy a page from userspace, take runtime PM and `tb->lock`, taint the kernel for direct user hardware mutation, parse lines, and call config-space or sideband write helpers.

Lane margining initialization probes link generation and capability registers, calculates limits, chooses an initial mode, and creates a `margining` directory with files for caps, lanes, mode, run, results, test type, optional margin direction, software-only controls, and Gen4 eye selection. Running a margining test validates lane configuration, temporarily disables CL states on a downstream switch when applicable, clears previous results, runs software or hardware margining, stores results, and restores CL state.

## Dependencies
The file depends on debugfs, seq_file, runtime PM, user copy helpers, bitfield macros, `tb.h`, and USB4 sideband/register helpers from `sb_regs.h` and other Thunderbolt code. It uses `tb_sw_read/write()`, `tb_port_read/write()`, capability iteration helpers, port type predicates, retimer structures, XDomain structures, USB4 sideband access, USB4 margining operations, link-width/generation helpers, CLx helpers, and runtime PM on switch/retimer/device objects.

## Integration Points
`domain.c` calls `tb_debugfs_init()` and `tb_debugfs_exit()` during Thunderbolt bus setup/teardown. Switch, XDomain, service, and retimer lifecycle code call the corresponding debugfs init/remove hooks. The DMA test service relies on `tb_service_debugfs_init()` to provide its parent directory. Margining hooks are attached to switch, XDomain, and retimer lifecycle so link diagnostics follow topology changes.

## Risks
- Write support directly mutates hardware and explicitly taints the kernel; malformed or ill-timed writes can desynchronize driver state from hardware.
- `sb_regs_write()` checks `bytes_read > sb_regs->size` instead of the matched `sb_reg->size`, which is a subtle validation hazard if register sizes differ.
- Many read/write paths hold `tb->lock` while doing hardware transactions; slow or wedged hardware can delay other topology operations.
- Margining can be destructive or disruptive depending on mode/capability, and the code only performs software validation around exposed capability bits and current link width.
- Runtime PM failures are not always checked after `pm_runtime_get_sync()`, following common kernel patterns but leaving hardware access dependent on PM state correctness.
- Debugfs lifetime depends on device teardown ordering; per-object remove functions must run before backing objects disappear.

## Test/Build Signals
Build coverage varies by configuration: base debugfs requires `CONFIG_DEBUG_FS`, write paths require `CONFIG_USB4_DEBUGFS_WRITE`, and margining paths require `CONFIG_USB4_DEBUGFS_MARGINING`. Runtime signals include creation/removal of expected debugfs directories, successful register dumps, correct path/counter formatting, successful sideband reads, safe failure returns for inaccessible registers, and successful lane margining result updates on capable hardware.
