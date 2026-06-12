# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_ptp.h

## Purpose

`ice_ptp.h` is the public PTP contract for the ICE driver. It declares the per-PF and per-port PTP data structures, timestamp tracker structures, state enums, pin definitions, register helper macros, externally used PTP functions, and no-op stubs used when `CONFIG_PTP_1588_CLOCK` is disabled.

The header documents how hardware Tx timestamp register indexes are partitioned. E810 devices have per-port timestamp blocks, while E82x-like devices share blocks by quad and assign each port a logical slice. This model is reflected in `struct ice_ptp_tx` through `block`, `offset`, and `len`.

## Important APIs and Data Structures

`struct ice_tx_tstamp` tracks a single outstanding Tx timestamp request. It stores the SKB pointer, request start time in jiffies, and the last cached raw timestamp for hardware that lacks a reliable ready bitmap.

`enum ice_tx_tstamp_work` names whether timestamp work is done or pending. This enum is declared here for timestamp worker status semantics, even though the current listed C file does not use it directly.

`struct ice_ptp_tx` tracks all Tx timestamp slots for one port. It owns a spinlock, an array of `struct ice_tx_tstamp`, `in_use` and `stale` bitmaps, hardware block and offset mapping, slot count, initialization/calibration flags, ready-bitmap capability, and the last low-latency timestamp index read by firmware.

`INDEX_PER_QUAD`, `INDEX_PER_PORT_E82X`, and `INDEX_PER_PORT` define the register allocation model: generic E82x ports get 16 indexes within a 64-entry quad block, while non-E82x ports get 64 indexes per port.

`struct ice_ptp_port` wraps the per-port state used by the PTP implementation. It contains the adapter list node, Tx tracker, delayed offset-validity work, PHY-start mutex, cached link state, Tx FIFO busy count, and logical port number.

`enum ice_ptp_tx_interrupt` defines whether a PF handles no Tx timestamp interrupts, only its own, or all ports' timestamps. This supports clock-owner handling for shared timestamp hardware.

`enum ice_ptp_state` defines the PTP lifecycle: uninitialized, initializing, ready, resetting, and error.

`enum ice_ptp_pin` and `enum ice_ptp_pin_nvm` name supported SDP/PTP pins and NVM connection identifiers. `struct ice_ptp_pin_desc` maps a user-visible pin name index to input and output GPIO numbers plus per-direction delay compensation.

`struct ice_ptp` is the main per-PF PTP state. It contains lifecycle state, Tx interrupt mode, the local `ice_ptp_port`, periodic work, cached PHC time and update jiffies, kthread worker, external timestamp IRQ bitmap, public and private pin descriptors, cached PEROUT and EXTTS requests, `ptp_clock_info`, registered `ptp_clock`, current hardware timestamp config, reset time, and timestamp diagnostic counters.

The header declares exported PTP functions when `CONFIG_PTP_1588_CLOCK` is enabled: clock index lookup, hardware timestamp get/set, timestamp mode restoration, EXTTS event handling, Tx timestamp request and completion helpers, timestamp IRQ handling, pending-work checks, PHC register reads, Rx timestamp extraction, reset/rebuild hooks, init/release hooks, link-change handling, and work queueing.

When PTP support is disabled, the same API surface is replaced by static inline stubs that return `-EOPNOTSUPP`, `-1`, `false`, `0`, or no-op behavior as appropriate.

## Control Flow

The header itself contains no executable control flow beyond static inline stubs, but it defines the state machine and call surface used by `ice_ptp.c`.

The expected lifecycle is `ice_ptp_init`, then operational calls while `state == ICE_PTP_READY`, then `ice_ptp_prepare_for_reset` and `ice_ptp_rebuild` around hardware resets, and finally `ice_ptp_release` during teardown.

The expected Tx timestamp flow is `ice_ptp_request_ts` from the transmit path, then either interrupt-driven `ice_ptp_ts_irq` and `ice_ptp_process_ts` or E810 low-latency `ice_ptp_req_tx_single_tstamp` and `ice_ptp_complete_tx_single_tstamp`. `struct ice_ptp_tx` fields determine which hardware register block and index are used.

The expected Rx timestamp flow is ring-level timestamp enablement through `ice_ptp_hwtstamp_set` and extraction through `ice_ptp_get_rx_hwts`, using cached PHC time maintained by the implementation.

The conditional compilation flow is important. Callers can include this header and invoke PTP helpers regardless of `CONFIG_PTP_1588_CLOCK`; disabled builds compile against stubs rather than requiring call-site ifdefs.

## Dependencies

The header includes `<linux/ptp_clock_kernel.h>`, `<linux/kthread.h>`, and `"ice_ptp_hw.h"`. It therefore depends on Linux PTP core types, kernel worker types, and ICE hardware PTP definitions.

The declarations reference ICE driver types including `struct ice_pf`, `struct ice_pkt_ctx`, `union ice_32b_rx_flex_desc`, and `enum ice_reset_req`, which are expected to be visible through surrounding ICE headers at include sites.

It depends on netdev and timestamping types such as `struct net_device`, `struct kernel_hwtstamp_config`, `struct netlink_ext_ack`, `struct sk_buff`, `irqreturn_t`, `struct ptp_system_timestamp`, `struct ptp_pin_desc`, `struct ptp_perout_request`, `struct ptp_extts_request`, and `struct ptp_clock_info`.

Register helper macros such as `GLTSYN_AUX_OUT`, `GLTSYN_AUX_IN`, `GLTSYN_CLKO`, `GLTSYN_TGT_L`, `GLTSYN_TGT_H`, `GLTSYN_EVNT_L`, and `GLTSYN_EVNT_H` depend on base register macros from included ICE hardware headers.

## Integration Points

Other ICE driver modules use this header to access PTP functionality without knowing the implementation details in `ice_ptp.c`. Likely integration points include probe/remove paths, reset management, link-state updates, interrupt handling, transmit timestamp setup, receive descriptor processing, and netdev timestamp configuration.

The `ptp_info_to_pf` and `ptp_port_to_pf` container macros bridge Linux PTP callbacks and per-port work items back to the owning `struct ice_pf`.

The `struct ice_ptp` member layout is embedded inside `struct ice_pf`; this makes PTP state directly available to the rest of the driver but also means initialization and cleanup order must coordinate with PF lifetime, adapter lifetime, IRQ lifetime, and VSI/ring lifetime.

The stubs are an integration guarantee for non-PTP builds. Code outside this file can call PTP helpers and receive predictable unsupported or empty behavior when the kernel is built without PTP clock support.

## Risks

The structs in this header define shared ownership and locking expectations. Misusing `struct ice_ptp_tx` without holding `lock` around bitmap and SKB fields can race timestamp completion, timeout cleanup, reset, or release.

`struct ice_ptp_tx` uses `u8` for `block`, `offset`, and `len`. This matches current timestamp block sizing but would need review if future hardware exposes larger register partitions.

The `last_ll_ts_idx_read` field is signed and initialized to `-1`, while many index calculations use unsigned types. Callers must preserve this convention to avoid wraparound bugs in low-latency E810 paths.

The header exposes many implementation details, especially the full `struct ice_ptp`. This is convenient for in-driver integration but increases coupling and makes unrelated driver code able to depend on internal PTP state.

The disabled stubs hide PTP behavior at compile time. Callers must still handle unsupported returns correctly, especially `-EOPNOTSUPP`, `-1`, `false`, and `0` timestamp values.

Pin and register count constants must remain synchronized with hardware capabilities and the implementation arrays in `ice_ptp.c`. A mismatch could produce out-of-bounds pin access or expose nonexistent channels to userspace.

## Test and Build Signals

The header should compile in both `CONFIG_PTP_1588_CLOCK=y/m` and disabled configurations. Disabled builds specifically test that all external callers can link against the inline stubs.

Build warnings to watch include incomplete type visibility, mismatched function prototypes with `ice_ptp.c`, missing register macros from hardware headers, and enum or struct drift between `ice_ptp.h` and `ice_ptp_hw.h`.

Runtime signals are indirect because the header primarily defines contracts. Successful signals include stable PTP init/release, correct hwtstamp set/get behavior, valid Tx timestamp slot allocation, correct Rx timestamp extraction, and clean reset/rebuild transitions using the declared APIs.

Structural tests or code review should verify that every declared non-static function has exactly one implementation when PTP is enabled and that the stub return values preserve caller expectations when PTP is disabled.
