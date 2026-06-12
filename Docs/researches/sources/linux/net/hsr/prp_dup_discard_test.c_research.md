# Research: sources/linux/net/hsr/prp_dup_discard_test.c

## Purpose

`prp_dup_discard_test.c` is a KUnit suite for PRP duplicate-discard behavior. It constructs minimal HSR/PRP frame-registry objects and verifies that `prp_register_frame_out()` records new sequence numbers, drops duplicates, expires old sequence blocks, and handles out-of-order or late LAN-B traffic.

## Important APIs and Data Structures

- Test fixture state is `struct prp_test_data`, containing two `hsr_port` objects, one `hsr_frame_info`, and one `hsr_node`.
- Fixture setup is `build_prp_test_data()`.
- Assertions use `check_prp_frame_seen()` and `check_prp_frame_unseen()`.
- Test cases are `prp_dup_discard_forward()`, `prp_dup_discard_drop_duplicate()`, `prp_dup_discard_entry_timeout()`, `prp_dup_discard_out_of_sequence()`, and `prp_dup_discard_lan_b_late()`.
- The suite is registered as `prp_duplicate_discard`.

## Control Flow

Each test allocates isolated fixture memory through KUnit, initializes the node's sequence block storage and xarray, sets the receive port, and then invokes `prp_register_frame_out()` with selected sequence numbers. Helper checks compute the sequence block index and bit position, then verify the expected bit state in the node sequence block.

The tests cover normal forwarding, immediate duplicate drops, timeout-driven cleanup by forcing block age beyond `HSR_ENTRY_FORGET_TIME`, acceptance of the first out-of-order copy, duplicate rejection when the second LAN copy arrives, and late LAN-B duplicate rejection after LAN-A has advanced.

## Dependencies

The file depends on KUnit, `hsr_main.h`, `hsr_framereg.h`, xarray sequence-block helpers, HSR port type constants, jiffies, and the KUnit export namespace `EXPORTED_FOR_KUNIT_TESTING`.

## Integration Points

It validates frame-registry logic used by PRP forwarding paths. The tests use internal HSR structures directly rather than exercising netdevices or real skb receive paths, so they provide focused coverage for duplicate-discard sequence bookkeeping.

## Risks

The fixture is intentionally minimal; regressions involving full forwarding, skb ownership, RCU, or multi-port lifecycle will not be caught here. The tests assume sequence block layout and `seq_port_cnt` semantics from the frame registry. Manual manipulation of block time must stay aligned with expiration logic.

## Test and Build Signals

Build signals include KUnit compilation with the HSR frame-registry testing namespace exported. Runtime signals are all five KUnit cases passing under the `prp_duplicate_discard` suite, with expected return values `0` for forwarded frames and `1` for duplicate drops, and correct sequence-bit state after timeout cleanup.
