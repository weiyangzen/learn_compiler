# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_masks.h

## Purpose
This auto-generated header defines bitfield shifts and masks for the top-level `ROT0` rotator control block. It turns the raw register addresses from `rot0_regs.h` into usable fields for engine enablement, completion signaling, throttling, queue/AXI setup, status observation, and interrupt masking.

## Important APIs/data structures
The file is entirely macro-based. Major field families include:
- Enable and mode control: `ROT0_KMD_MODE_EN`, `ROT0_CPL_QUEUE_EN_Q_EN`, `ROT0_QMAN_CFG_FORCE_STOP`.
- AXI attributes: `ROT0_CPL_QUEUE_AXI_{CACHE,PROT}`, `ROT0_CPL_MSG_AXI_{CACHE,PROT}`, `ROT0_AXI_WB_{CACHE,PROT}`.
- Error reporting: `ROT0_ERR_CFG_STOP_ON_ERR`, `ROT0_ERR_STATUS_*` for HBW/LBW/QMAN read-write faults.
- Backpressure and buffering: `WBC_*`, `RSB_*`, `MRSB_*` fields for max outstanding, rate limiting, occupancy, monitor counts, and cache/gating knobs.
- Interrupt-related state: `ROT0_MSS_SEI_STATUS_I0..I21`, `ROT0_MSS_SEI_MASK`, `ROT0_MSS_SPI_STATUS_I0..I7`, `ROT0_MSS_SPI_MASK`.
- Clock/pad controls: `ROT0_DISABLE_PAD_CALC`, `ROT0_CLK_EN_*`, `ROT0_MSS_STS_IS_HALT`.

## Control flow
The header has no code paths. The implied consumer flow is:
1. Compose control words using shift/mask macros.
2. Write top-level rotator and completion-queue settings.
3. Poll or read status fields for in-flight counts, occupancy, halt state, and error causes.
4. Mask or inspect interrupt summary bits during runtime fault handling.

The presence of monitor fields and rate limiter controls suggests software may both configure the block and continuously observe runtime pressure.

## Dependencies
- Paired with `rot0_regs.h`, which supplies the MMIO offsets for every field described here.
- Conceptually linked to `rot0_desc_regs.h`, because descriptor execution errors would surface in the top-level status fields defined here.
- Depends on generic bitfield helper patterns in surrounding driver code.

## Integration points
- Rotator initialization code can enable the engine, setup completion queues, and program AXI attributes.
- Runtime scheduling or QoS code can tune WBC/RSB/MRSB rate limiters and outstanding-transaction caps.
- Error-handling code can decode whether failures came from rotator HBW reads/writes, QMAN traffic, or LBW writes.
- Debug code can sample monitor timestamps, context IDs, and halt indicators.

## Risks
- The file contains multiple closely related field families (`WBC`, `RSB`, `MRSB`) with similar semantics; writing the wrong register/field pair is easy.
- `ERR_STATUS` is summary-only from this header’s perspective; software still needs external context to clear or recover from errors.
- Interrupt status fields are raw bitmaps with no inline symbolic names for each source beyond numbered lanes.
- As with other generated mask headers, write ordering and side effects are not documented here.

## Test/build signals
- Build signal: preprocessing success and consistent pairing with `rot0_regs.h`.
- Runtime signal: valid integration should show sensible occupancy/inflight values and stable interrupt mask behavior under load.
