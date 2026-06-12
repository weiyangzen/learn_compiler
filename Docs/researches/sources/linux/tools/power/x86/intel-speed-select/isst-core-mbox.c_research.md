# Research: sources/linux/tools/power/x86/intel-speed-select/isst-core-mbox.c

## Purpose

`isst-core-mbox.c` implements the `struct isst_platform_ops` backend for API version 1 mailbox-based Intel Speed Select platforms. It translates common `isst_*` operations into mailbox, MSR, MMIO, and sysfs interactions for config TDP levels, base-freq, turbo-freq, core-power/CLOS, TRL buckets, and uncore frequency adjustment.

## Important APIs and Data Structures

- `mbox_get_platform_ops()` returns the static `mbox_ops` dispatch table consumed by `isst-core.c`.
- `_send_mbox_command()` is the central mailbox helper using `ISST_IF_MBOX_COMMAND` on `/dev/isst_interface`.
- `_send_mmio_command()` handles direct IO register access for some CLOS operations through `ISST_IF_IO_CMD`.
- `mbox_delay` and `mbox_retries` are adjustable platform parameters set through `mbox_update_platform_param()`.
- Backend callbacks populate shared data structures from `isst.h`: `struct isst_pkg_ctdp`, `struct isst_pkg_ctdp_level_info`, `struct isst_pbf_info`, `struct isst_fact_info`, and `struct isst_clos_config`.
- Mailbox command constants such as `CONFIG_TDP`, `CONFIG_CLOS`, `CONFIG_TDP_GET_TDP_INFO`, and `CLOS_PM_CLOS` define the wire-level request shape.

## Control Flow

The core wrapper selects this backend for API version 1. Most callbacks build a mailbox command with command, subcommand, parameter, and request data, then decode bitfields from the response.

Important paths:

- `mbox_get_config_levels()` fetches version, number of levels, current level, lock, and enable flags.
- `mbox_get_ctdp_control()` reads FACT/PBF support and enabled flags, then calls `isst_read_pm_config()` to add SST-CP state.
- `mbox_get_tdp_info()` gathers package TDP, ratio, TjMax, uncore frequencies, P1 frequencies, AMX P1, and memory frequency.
- `mbox_get_coremask_info()` reads one or two 32-bit core mask words and maps punit core IDs to logical CPU masks.
- `mbox_get_get_trl()` reads two 32-bit response words to fill eight turbo ratio buckets.
- `mbox_set_tdp_level()` checks the config TDP lock MSR before sending a set-level command.
- `mbox_get_pbf_info()` reads high/low base frequencies, PBF core mask, TDP, and temperature limits.
- `mbox_set_pbf_fact_status()` preserves the opposite feature bit and toggles PBF or FACT in TDP control.
- CLOS functions read/write PM QoS config, CLOS parameters, and PQR associations.

## Dependencies

The backend depends on `/dev/isst_interface`, the kernel `isst_if` ioctl ABI, mailbox and IO kernel modules, MSR helper functions from `isst-core.c`, topology helpers from `isst-config.c`, display error helpers, and sysfs uncore frequency files under `/sys/devices/system/cpu/intel_uncore_frequency/`.

## Integration Points

`mbox_ops` satisfies the common platform API declared in `isst.h`. Higher-level command handlers in `isst-config.c` never call mailbox functions directly; they call `isst_*` wrappers in `isst-core.c`, which dispatch here. This backend also calls back into common wrappers such as `isst_read_pm_config()` and `isst_get_ctdp_levels()` to share validation and state handling.

## Risks

- `_send_mbox_command()` exits the process for missing mailbox kernel module support (`ENOTTY`) rather than returning a recoverable error.
- CLOS commands have a non-SKX special case that redirects to MMIO for selected subcommands; behavior differs by platform.
- Bitfield decoding is tightly coupled to hardware ABI layout.
- Uncore sysfs writes ignore some failures and may silently leave frequencies unchanged.
- FACT low-priority ratios only fill three entries from the mailbox response, while newer platforms may expose more TRL levels through EMR handling.
- The retry loop returns failure only after retries are exhausted; transient errors can still leave partial state changes.

## Test and Build Signals

Build coverage should catch missing constants or struct field changes from `<linux/isst_if.h>`. Runtime tests need mailbox-capable hardware and kernel modules. Useful signals include successful `perf-profile info`, `base-freq info -l <level>`, `turbo-freq info -l <level>`, CLOS get/config/assoc commands, debug traces showing mailbox request/response pairs, and error output when modules are absent.
