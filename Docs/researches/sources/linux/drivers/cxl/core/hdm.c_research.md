# Research: sources/linux/drivers/cxl/core/hdm.c

## Purpose
This file is the CXL HDM decoder core. It maps HDM decoder register blocks, discovers or emulates decoder objects, manages DPA allocation state for endpoint decoders, and provides commit/reset helpers that synchronize Linux decoder objects with hardware decoder programming rules.

## Important APIs and Data Structures
`struct cxl_rwsem cxl_rwsem` is defined here and provides the shared `region` and `dpa` rwsems that many CXL core paths use for topology and DPA consistency.

`struct cxl_hdm` is not defined here but is the main runtime object manipulated by this file. It stores mapped HDM register pointers, decoder counts, target counts, and capability masks.

DPA management revolves around the resource tree rooted at `cxlds->dpa_res`, plus per-endpoint-decoder `dpa_res` and `skip` fields.

Important exported APIs include `cxl_dpa_setup()`, `devm_cxl_dpa_reserve()`, `cxl_dpa_size()`, `cxl_dpa_free()`, `cxl_port_commit_reap()`, `devm_cxl_switch_port_decoders_setup()`, and `devm_cxl_endpoint_decoders_setup()`.

## Control Flow
Decoder setup starts in either `devm_cxl_switch_port_decoders_setup()` or `devm_cxl_endpoint_decoders_setup()`. Both call `devm_cxl_setup_hdm()` to map or emulate HDM capability state, then call `devm_cxl_enumerate_decoders()` to allocate Linux decoder devices and initialize them from hardware or DVSEC-derived state.

`devm_cxl_setup_hdm()` decides between several modes. If there is no component register resource but DVSEC range registers are usable, it creates a decoder-count-only context for emulation. If HDM registers exist, it maps them, parses capability bits with `parse_hdm_decoder_caps()`, and optionally falls back to DVSEC emulation when `should_emulate_decoders()` says the hardware registers should not be trusted yet.

Enumeration then loops hardware instance by hardware instance. `init_hdm_decoder()` reads committed state, base, size, interleave settings, target maps, and endpoint skip values. For endpoints with committed decoders it also reserves DPA ranges, tracks skip, and marks the decoder AUTO. For DVSEC-emulated endpoints, `cxl_setup_hdm_decoder_from_dvsec()` synthesizes a locked enabled decoder and reserves DPA from the range-register view.

DPA allocation has its own lifecycle. `cxl_dpa_setup()` builds partition resources. `cxl_dpa_alloc()` and `devm_cxl_dpa_reserve()` reserve per-decoder ranges in strict hardware order, optionally accounting for skipped capacity between partitions. `cxl_dpa_free()` only succeeds for the highest allocated decoder that is not attached to a region and not enabled in hardware.

Hardware programming is performed by `cxl_decoder_commit()`, which verifies in-order commit, blocks endpoint commits during sanitize activity, writes base/size/interleave/targets or skip through `setup_hw_decoder()`, waits up to 20 ms in `cxld_await_commit()`, and then marks the decoder enabled.

Reset uses `cxl_decoder_reset()`. It clears the commit bit, zeros size/base registers, updates commit bookkeeping, and moves endpoint decoders to MANUAL state so userspace must reprogram them.

## Dependencies
This file depends on endpoint DVSEC decoding and HDM enable behavior from `pci.c`, especially `cxl_dvsec_rr_decode()`, `cxl_hdm_decode_init()`, and `cxl_port_get_possible_dports()`.

It also coordinates with `memdev.c` indirectly through sanitize state checks on `struct cxl_memdev_state`.

Mailbox-independent DPA state created here is consumed by `memdev.c` poison and repair validation paths and by `edac.c` repair DPA boundary checks.

Kernel dependencies include resource tree management, device-managed cleanup, seq_file debug dumping, sleep/delay helpers, and readl/writel register access.

## Integration Points
`cxl_dpa_debug()` publishes the DPA resource tree for debug consumers.

The exported DPA helpers are the main allocation interface for endpoint decoder setup and later runtime decoder management.

The `cxl_rwsem` locks defined here are used across files: `memdev.c`, `mbox.c`, and `edac.c` all acquire them when translating between DPA, HPA, region membership, or repair safety.

Decoder commit/reset hooks attached here become the backend used by higher-level region and decoder orchestration code.

## Risks
Ordering constraints are strict. Allocation, commit, and free operations all assume hardware instance order. Any caller bug that violates that order gets `-EBUSY`, and partial setup state can become difficult to reason about.

DVSEC emulation and true HDM state coexist in the same codepath. Misdetecting when to emulate versus when to trust hardware could create incorrect AUTO decoder state or reserve the wrong DPA ranges.

`request_skip()` models wasted capacity across partitions. That logic is subtle and relies on resource-tree invariants; a bug there would surface as overlapping allocations or capacity leakage.

Committed hardware state is trusted only after a settle delay, but transient firmware behavior around teardown or boot races is still an obvious fragility point.

## Test and Build Signals
There are no tests in this file.

Observable runtime signals include `dev_dbg()` / `dev_warn()` messages about invalid ranges, out-of-order commit, failed DPA reservation, or invalid interleave encoding, plus the presence and state of decoder devices created during setup.
