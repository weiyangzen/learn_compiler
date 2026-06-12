# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn20/dcn20_mmhubbub.c

## Purpose
Implements DCN2.0 MMHUBBUB MCIF writeback programming for buffer addresses, arbitration, interrupts, enable/disable, frame dumping, and object construction.

## Important APIs/Data Structures
- `mmhubbub2_config_mcif_buf()` programs four luma/chroma buffer addresses, sizes, pitches, fences, and warmup pitch.
- `mmhubbub2_config_mcif_arb()` programs timing, urgent watermarks, p-state watermarks, QoS, slice size, and arbitration slice.
- `mmhubbub2_config_mcif_irq()`, `mmhubbub2_enable_mcif()`, and `mmhubbub2_disable_mcif()` control interrupts and buffer-manager enable.
- `mcifwb2_dump_frame()` locks buffers, copies luma/chroma memory, and fills dump metadata.
- `dcn20_mmhubbub_construct()` installs `dcn20_mmhubbub_funcs`.

## Control Flow
Configuration functions translate caller parameter structures into register writes using the DC register helper macros. Buffer programming writes each of the four buffer address pairs, then size and pitch fields. Arbitration programming selects each watermark slot in turn and writes CLI/p-state values. Construction initializes base context, instance, function table, and register/shift/mask tables.

## Dependencies
- Includes `reg_helper.h`, `resource.h`, `mcif_wb.h`, and `dcn20_mmhubbub.h`.
- Uses `struct mcif_buf_params`, `struct mcif_arb_params`, `struct mcif_irq_params`, and `struct mcif_wb_frame_dump_info`.

## Integration Points
- Provides the `mcif_wb_funcs` implementation consumed by display writeback code.
- DCN32 reuses exported DCN20 helpers for enable/disable, IRQ, and dump-frame behavior.
- Register tables are supplied by generation-specific resource construction code.

## Risks
- Address packing via `MCIF_ADDR()` and `MCIF_ADDR_HIGH()` assumes register address format and 256-byte alignment.
- Frame dump copies depend on caller-provided buffers and pitches being valid.
- Watermark and arbitration parameters are hardware-timing-sensitive and can affect writeback underflow/overrun behavior.

## Test/Build Signals
- No unit tests are present.
- Build coverage checks function-table and register-field compatibility.
- Runtime signals include writeback enablement, interrupt behavior, frame dumps, and absence of MCIF overrun status.
