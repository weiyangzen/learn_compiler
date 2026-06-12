# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pip-defs.h

## Purpose
This header defines the full CSR surface for the Packet Input Processing block. It is the hardware contract behind PIP parsing, QoS mapping, tagging, port configuration, alternate skip rules, statistics, exception reporting, and parser-global policy.

## Important APIs/data structures
- `CVMX_PIP_*` macros compute addresses for global controls, per-port controls, tag state, QoS tables, alternate skip tables, statistics, and interrupt registers.
- `union cvmx_pip_gbl_cfg` and `cvmx_pip_gbl_ctl` define top-level parser behavior such as IP exception handling, VLAN/QoS policy, DSA handling, ring enablement, and tagging synchronization.
- `union cvmx_pip_prt_cfgx` is the central per-port configuration structure. Important fields include `skip`, parse `mode`, DSA/HIGIG enablement, CRC enforcement, VLAN/diffserv QoS selection, watcher selection, dynamic receive-side storage, raw-drop behavior, and frame-length checking.
- `union cvmx_pip_prt_cfgbx` adds per-port BPID/base and alternate-skip/bsel controls on later chips.
- `union cvmx_pip_prt_tagx` governs POW group/tag derivation: base group, group-tag masks, tag mode, which header bytes contribute to tags, whether hardware checksum contributes, and whether the port number is injected.
- `union cvmx_pip_qos_vlanx`, `cvmx_pip_qos_diffx`, and `cvmx_pip_qos_watchx` implement priority/classification tables.
- `union cvmx_pip_int_en` and `cvmx_pip_int_reg` define parser fault interrupts such as CRC, backpressure, bad tag, skipper runt, frame size errors, and puny packets.
- `union cvmx_pip_stat*_prtx`, `cvmx_pip_stat_inb_*`, and `cvmx_pip_xstat*_prtx` describe the packet and octet accounting registers used by status readers.
- The header contains many model-specific sub-structs (`cn30xx`, `cn50xx`, `cn61xx`, `cn68xxp1`, etc.), reflecting real register-layout changes.

## Control flow
There are no functions, but the register model implies a stable programming sequence:
1. Configure global parse/error behavior with `GBL_CFG` and `GBL_CTL`.
2. Program per-port parsing, QoS, base buffer pool, and tag policies through `PRT_CFGX`, `PRT_CFGBX`, and `PRT_TAGX`.
3. Fill VLAN/diffserv/watcher tables.
4. Read or clear `STAT_CTL`, then sample the various `STAT*` and `STAT_INB_*` counters.
5. Enable and inspect `INT_EN` / `INT_REG` during exception handling.

## Dependencies
- Depends on `CVMX_ADD_IO_SEG`, 64-bit integer types, and `__BIG_ENDIAN_BITFIELD`.
- Consumed by `cvmx-pip.h`, which provides the actual inline helper flow over these unions.
- Requires callers to select the correct model-specific struct variant when silicon layouts differ.

## Integration points
- Directly consumed by `cvmx-pip.h` for port configuration, QoS mapping, stats retrieval, CRC setup, and tag-mask manipulation.
- Feeds packets into POW/SSO by defining group, QoS, and tag semantics in `PRT_TAGX` and related controls.
- Connects to PKO indirectly through system-level packet pipeline configuration and through shared port/PKIND concepts on some SoCs.

## Risks
- This file is dense with variant layouts; porting code across Octeon generations without checking the exact struct flavor is risky.
- Statistics and interrupt registers are easy to mis-handle because some flows require explicit control writes before reads.
- Per-port config mixes parser mode, drop policy, QoS selection, and buffer-pool setup in one union, so stale read-modify-write patterns can unintentionally change unrelated behavior.
- Tagging fields are semantically subtle; wrong byte-selection or group-tag masks can silently steer work to the wrong POW group.

## Test/build signals
- Build signal: headers using `union cvmx_pip_*` should compile cleanly with shared CSR helpers and Octeon model macros.
- Runtime signal: correct packet parsing, expected POW group/tag assignment, sensible counters, and interrupt delivery confirm the definitions are aligned.
- Diagnostic signal: parser exceptions reflected in `INT_REG` or statistics mismatches usually point to configuration errors in the unions exposed here.
