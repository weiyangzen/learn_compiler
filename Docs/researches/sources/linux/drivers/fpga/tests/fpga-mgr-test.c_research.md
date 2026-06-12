# Research: sources/linux/drivers/fpga/tests/fpga-mgr-test.c

## Purpose
This KUnit suite validates the FPGA manager core programming sequence using a fake manager. It checks manager lookup/locking and verifies that buffered and scatter-gather image loads move through parse, init, write, and completion states in order.

## Important APIs/Data Structures
`struct mgr_ctx` holds the fake `fpga_manager`, image info, KUnit device, and `struct mgr_stats`. `mgr_stats` records callback order, manager state seen by each callback, and whether header/image byte patterns match. `fake_mgr_ops` enables `skip_header`, `parse_header`, `write_init`, `write`, `write_sg`, and `write_complete`.

## Control Flow
`init_test_buffer()` creates a synthetic image with a fixed header and payload pattern. `op_parse_header()` sets `info->header_size` and `info->data_size`, then checks the header. The buffer-load test uses `img_info->buf`; the scatter-gather test allocates one SG entry and uses `img_info->sgt`. Both call `fpga_mgr_load()` and assert callback states and sequence numbers.

## Dependencies
The test depends on KUnit, `linux/fpga/fpga-mgr.h`, scatterlist helpers, and devm FPGA manager registration. Cleanup uses KUnit action wrappers for SG tables and image info.

## Integration Points
It exercises the manager core API used by real FPGA manager drivers such as Zynq, ZynqMP, Versal, TS-73xx, and Xilinx core-backed transports.

## Risks
The fake callbacks return success even when pattern checks fail, so assertions catch core sequencing issues but do not test manager error unwinding deeply. The SG case uses a single entry, leaving fragmented SG edge cases to other coverage.

## Test/Build Signals
Builds as KUnit suite `fpga_mgr`. Passing output confirms `fpga_mgr_get()`, lock exclusion, buffer image load, SG image load, header skipping, state transitions, and callback order.
