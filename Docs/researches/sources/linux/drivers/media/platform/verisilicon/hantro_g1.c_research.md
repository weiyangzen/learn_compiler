# Research: sources/linux/drivers/media/platform/verisilicon/hantro_g1.c

## Purpose
`hantro_g1.c` contains common interrupt and reset handling for the G1 decoder block. It is the small hardware-control layer used by G1 codec run functions after they start decoding.

## Important APIs/Data Structures
- `hantro_g1_irq(int irq, void *dev_id)` reads `G1_REG_INTERRUPT`, maps the ready bit to `VB2_BUF_STATE_DONE` and all other interrupt completions to `VB2_BUF_STATE_ERROR`, clears interrupt state, gates the decoder clock, and calls `hantro_irq_done()`.
- `hantro_g1_reset(struct hantro_ctx *ctx)` disables decoder IRQs, gates the decoder clock, and writes `G1_REG_SOFT_RESET`.
- Uses `struct hantro_dev`, `struct hantro_ctx`, `vdpu_read()`, and `vdpu_write()`.

## Control Flow
The IRQ path is simple: hardware raises the G1 decoder interrupt, the handler reads status, determines success/error from `G1_REG_INTERRUPT_DEC_RDY_INT`, clears the interrupt register, writes the clock-gate bit, and delegates job completion to the common driver. Reset writes an interrupt-disable value and soft-reset bit when the watchdog or codec reset path asks for recovery.

## Dependencies
It depends on `hantro.h` for device/context helpers and `hantro_g1_regs.h` for register offsets and bit definitions.

## Integration Points
- Variant IRQ tables reference `hantro_g1_irq`.
- Codec ops for G1 decoders can use `hantro_g1_reset` as their `.reset` callback.
- Completion flows into `hantro_drv.c` through `hantro_irq_done()`.

## Risks
- Any non-ready interrupt status is collapsed to a generic error, losing detailed G1 error cause unless debug register tracing is enabled elsewhere.
- The handler clears the entire interrupt register with zero; future G1 variants with sticky diagnostic bits would need review.
- Reset is a register-level soft reset only and assumes the surrounding driver has serialized jobs and clock/power state.

## Test/Build Signals
- Build requires G1 register definitions and common Hantro symbols.
- Runtime success is visible as completed V4L2 buffers after G1 MPEG-2/H.264/VP8 jobs; failures should complete buffers with error or trigger the common watchdog path.
