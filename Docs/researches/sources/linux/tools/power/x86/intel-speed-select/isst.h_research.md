# Research: sources/linux/tools/power/x86/intel-speed-select/isst.h

## Purpose

`isst.h` is the shared interface definition for the Intel Speed Select user-space tool. It collects includes, protocol constants, bit helpers, common data structures, platform operation callbacks, and cross-file function prototypes used by the CLI, core abstraction layer, mailbox backend, TPMI backend, daemon, and display code.

## Important APIs and Data Structures

- Bit helpers: `BIT`, `BIT_ULL`, `GENMASK`, and `GENMASK_ULL`.
- Mailbox command constants define config TDP, PBF, FACT, CLOS, PM config, and offset values.
- Topology limits: `MAX_PACKAGE_COUNT`, `MAX_DIE_PER_PACKAGE`, and `MAX_PUNIT_PER_DIE`.
- `struct isst_id` is the common identifier for a logical CPU or power domain: `cpu`, `pkg`, `die`, and `punit`.
- Feature structures include `struct isst_clos_config`, `struct isst_pbf_info`, `struct isst_fact_bucket_info`, `struct isst_fact_info`, `struct isst_pkg_ctdp_level_info`, and `struct isst_pkg_ctdp`.
- `enum isst_platform_param` names tunable platform parameters such as mailbox delay/retry count.
- `struct isst_platform_ops` defines the backend contract for mailbox and TPMI implementations.

## Control Flow

The header does not implement control flow, but it shapes it. `isst-config.c` initializes platform info and calls `isst_set_platform_ops()`. `isst-core.c` stores the selected `struct isst_platform_ops` and dispatches common wrapper calls to backend callbacks. Backends fill the shared structures, and display functions render them.

The prototypes expose three main groups:

- Common infrastructure: debug/output, topology, CPU masks, platform detection, cgroup, and daemon helpers.
- Speed Select operations: cTDP, PBF, FACT, TRL, CLOS, and display routines.
- Backend providers: `mbox_get_platform_ops()` and `tpmi_get_platform_ops()`.

## Dependencies

`isst.h` includes standard C/POSIX headers, CPU affinity and resource headers, ioctl support, and `<linux/isst_if.h>`. Because it is included broadly, its dependency choices affect all Speed Select translation units.

## Integration Points

This header is the contract boundary among all Speed Select files in this work item. The data structures are populated by `isst-core-mbox.c` and `isst-core-tpmi.c`, processed by `isst-core.c`, orchestrated by `isst-config.c` and `isst-daemon.c`, and rendered by `isst-display.c`.

## Risks

- Shared constants must stay synchronized with the kernel `isst_if` ABI and hardware mailbox definitions.
- `struct isst_platform_ops` additions require every backend table to be updated.
- Public prototypes include many global helpers, increasing coupling between translation units.
- Fixed maximum topology dimensions can reject or mishandle future systems with larger package/die/punit counts.
- Typographical compatibility matters: field and prototype changes can cascade through the whole tool.

## Test and Build Signals

The primary signal is a complete build of all Intel Speed Select objects against the target kernel headers. Additional validation comes from running read-only info commands on mailbox and TPMI systems, checking that both backend ops tables satisfy the full callback contract, and confirming display output consumes every populated field without missing prototypes.
