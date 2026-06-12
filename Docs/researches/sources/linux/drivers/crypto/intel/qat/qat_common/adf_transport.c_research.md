# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_transport.c

## Purpose
Implements the QAT ETR transport layer that allocates ring buffers, programs ring CSRs, sends firmware messages, drains response rings, and creates or tears down the per-device bank/ring transport state used by higher crypto and compression code.

## Important APIs/data structures
Exports `adf_send_message()`, `adf_ring_nearly_full()`, `adf_create_ring()`, `adf_remove_ring()`, `adf_init_etr_data()`, `adf_cleanup_etr_data()`, and `adf_response_handler()`. Core state lives in `struct adf_etr_ring_data`, `struct adf_etr_bank_data`, and `struct adf_etr_data` from `adf_transport_internal.h`. Hardware-facing behavior depends on `struct adf_hw_csr_ops`, ring sizing macros from `adf_transport_access_macros.h`, and config lookup helpers such as `adf_cfg_get_param_value()`.

## Control flow
`adf_init_etr_data()` allocates transport-wide bank storage, creates a `transport` debugfs directory, and calls `adf_init_bank()` for each bank. `adf_init_bank()` zeroes ring CSRs, allocates ring arrays and shared `inflights` counters, configures interrupt coalescing, and enables bank interrupt sources. `adf_create_ring()` validates config, reserves a ring bit, initializes DMA-backed ring memory through `adf_init_ring()`, updates arbitration, installs debugfs, and optionally enables interrupts. Transmit path uses `adf_send_message()` to increment `inflights`, copy the message into the ring, advance `tail`, and write the hardware tail CSR. Receive path uses `adf_response_handler()` -> `adf_ring_response_handler()` -> `adf_handle_response()` to scan non-empty response rings, invoke callbacks, clear entries with `ADF_RING_EMPTY_SIG`, decrement `inflights`, and write the new head CSR. Removal and cleanup reverse those steps and free coherent DMA buffers.

## Dependencies
Relies on Linux DMA, spinlocks, tasklet-compatible locking, debugfs, and device config APIs. The file is tightly coupled to hardware helper macros such as `GET_CSR_OPS()`, `GET_MAX_BANKS()`, `GET_NUM_RINGS_PER_BANK()`, `adf_get_etr_base()`, and `adf_update_ring_arb()`.

## Integration points
Upper-layer algorithm code uses `adf_create_ring()` and `adf_send_message()` indirectly through QAT instance setup and the backlog helpers in `qat_algs_send.c`. Interrupt/tasklet code in `adf_vf_isr.c` schedules `adf_response_handler()` for bank 0. Debug support is delegated to `adf_transport_debug.c`.

## Risks
Correctness depends on shared `inflights` counters between paired TX/RX rings and on ring-size encoding matching hardware expectations; a mismatch silently degrades into wrong capacity accounting. `adf_cleanup_etr_data()` calls `adf_cleanup_etr_handles()` and then also frees `etr_data->banks->rings`, even though each bank cleanup already frees its own `rings` allocation; that is a notable lifetime hazard. Ring empty detection is sentinel-based, so firmware and software must agree on `0x7F7F7F7F` initialization semantics.

## Test/build signals
Build signals are the exported transport symbols and the fact that the code compiles only in a fully wired QAT driver environment with CSR ops and config strings available. Useful runtime signals are successful ring creation, debugfs `transport/bank_*` visibility, interrupt-driven callback completion, and absence of `Ring address not aligned`, `Invalid ring number`, or `Invalid tx rings mask config` device errors.
