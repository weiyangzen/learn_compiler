# Research: sources/linux/drivers/cxl/core/mbox.c

## Purpose
This file is the central CXL mailbox policy and transport layer for type-3 memory devices. It defines the driver-visible command table, validates userspace mailbox IOCTLs, enumerates supported commands from the Command Effects Log, drives event-log collection and clearing, initializes poison/security capability state, and provides several core mailbox-backed helpers used during memdev bring-up.

## Important APIs and Data Structures
`cxl_mem_commands[]` is the driver command catalog. It maps CXL command IDs to fixed or variable input/output sizes, hardware opcodes, and force-enable flags.

`cxl_internal_send_cmd()` is the kernel-internal mailbox wrapper. It enforces payload-size limits, delegates to `mbox_send`, checks mailbox/device return codes, and validates output length semantics.

`cxl_query_cmd()` and `cxl_send_cmd()` implement the UAPI IOCTL surface used by `memdev.c`.

`cxl_enumerate_cmds()` plus `cxl_walk_cel()` parse the Command Effects Log and set command enable bits, feature capability level, poison command bits, and security command bits.

Event handling centers on `cxl_mem_get_event_records()`, `cxl_mem_get_records_log()`, and `cxl_clear_event_record()`. Poison state is initialized by `cxl_poison_state_init()`.

## Control Flow
Userspace IOCTL handling starts when `memdev.c` routes `CXL_MEM_SEND_COMMAND` here. `cxl_send_cmd()` copies in the user request, validates it with `cxl_validate_cmd_from_user()`, builds a mailbox command through `cxl_mbox_cmd_ctor()`, sends it with `handle_mailbox_cmd_from_user()`, and copies the final return size and device return code back to userspace.

Validation is layered. `cxl_to_mem_cmd()` checks command ID, enabled/exclusive state, and expected sizes for standard commands. `cxl_to_mem_cmd_raw()` separately handles the RAW path, applies lockdown and opcode restrictions, and blocks dangerous command sets like security, poison, partition changes, LSA writes, and firmware activation unless `raw_allow_all` overrides the policy.

Device capability discovery starts in `cxl_enumerate_cmds()`. It fetches supported logs, looks for the CEL UUID, pulls the full CEL via repeated `GET_LOG` transfers, and lets `cxl_walk_cel()` mark supported commands and feature/security/poison capability bits. Commands marked `CXL_CMD_FLAG_FORCE_ENABLE` are enabled even if the CEL is incomplete.

Bring-up helpers then build on that state. `cxl_dev_state_identify()` issues IDENTIFY and caches capacity, partition alignment, LSA size, firmware revision, and poison-list limits. `cxl_mem_dpa_fetch()` derives partition layout, optionally by reading GET PARTITION INFO. `cxl_set_timestamp()`, `cxl_get_dirty_count()`, and `cxl_arm_dirty_shutdown()` provide smaller mailbox-backed lifecycle utilities.

Event processing is mailbox-driven. `cxl_mem_get_event_records()` checks event status bits and drains each log type. `cxl_mem_get_records_log()` loops until a log is empty, traces each record, emits overflow traces when flagged, and clears returned handles in bounded batches through `cxl_clear_event_record()`.

Security and sanitize flow through `cxl_mem_sanitize()`, which refuses to run unless the memdev is attached to an endpoint with zero committed decoders. The actual command path, `__cxl_mem_sanitize()`, first queries security state and blocks sanitize/secure-erase if passphrase policy rules are not satisfied.

## Dependencies
This file depends on mailbox transport callbacks provided through `struct cxl_mailbox`.

It integrates with `mce.c` through `cxl_memdev_state_create()`, which registers the MCE notifier during memdev-state allocation.

It depends on `hdm.c` locks and translation helpers during event tracing and sanitize safety checks, and on `edac.c` through exported record-caching hooks `cxl_store_rec_gen_media()` and `cxl_store_rec_dram()`.

Kernel subsystem dependencies include debugfs, security lockdown, mutexes, rcuwait, tracepoints, and firmware/time helpers.

## Integration Points
`memdev.c` uses this file for nearly all mailbox-backed behavior: IOCTL dispatch, identify, DPA fetch, poison state initialization, firmware support checks, dirty shutdown support, and sanitize operations.

`features.c` builds its feature transport on top of `cxl_internal_send_cmd()`.

`edac.c` depends on event records being traced and cached from here so that repair operations can validate current-boot errors.

The module init hook `cxl_mbox_init()` exposes the `raw_allow_all` policy knob through debugfs.

## Risks
The RAW path is intentionally dangerous. Policy filters reduce risk, but a misclassification of unsafe opcodes or a debugfs override can expose fragile device operations to userspace.

Event draining clears records after tracing them. If tracing or higher-level consumers are incomplete, clearing is still attempted, so records can be lost from the device even when not fully acted on elsewhere.

Feature-capability detection depends on CEL contents. If firmware omits CEL entries or returns malformed logs, the driver can under-enable features or fall back to only force-enabled commands.

Sanitize safety is based on topology state and zero committed decoders. If that state is stale or racing with decoder management, sanitize could be rejected incorrectly or, in the worst case, run under unsafe assumptions.

## Test and Build Signals
No tests are embedded here.

Runtime signals include debug logs for enabled/unsupported opcodes, trace events for event and poison handling, debugfs `raw_allow_all`, and mailbox return-code translation paths that distinguish transport failure from device-command failure.
