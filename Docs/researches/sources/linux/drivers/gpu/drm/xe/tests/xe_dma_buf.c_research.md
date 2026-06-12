# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_dma_buf.c

## Purpose
This live KUnit file validates dma-buf export/import behavior for Xe BOs, especially same-driver import, residency, dynamic attachment, and peer-to-peer eligibility.

## Important APIs/Data Structures
Helpers include `p2p_enabled()`, `is_dynamic()`, `check_residency()`, `xe_test_dmabuf_import_same_driver()`, and `dma_buf_run_device()`. It defines `nop2p_attach_ops`, `test_params`, and uses a private parameter structure embedded in test state.

## Control Flow
The test creates/export BOs, imports them through dma-buf paths, attaches with different p2p/dynamic modes, maps attachments, checks expected residency and sg-table placement, and cleans up references. `dma_buf_run_device()` iterates parameter combinations on live devices.

## Dependencies
It depends on KUnit, Xe live helpers, PCI live-device parameters, BO/device/PM APIs, dma-buf attach/map operations, and the Xe test-private helper contract.

## Integration Points
The file exports `xe_dma_buf_test_suite` for `xe_live_test_mod.c`. It integrates Xe GEM/BO memory placement with Linux dma-buf sharing infrastructure.

## Risks
Residency expectations can differ by memory type, p2p capability, and dynamic attachment behavior. Live tests rely on real device memory topology and runtime PM state.

## Test/Build Signals
Suite name is `xe_dma_buf`. Passing signals are successful same-driver import/export, correct attachment behavior for parameter combinations, and expected residency assertions.
