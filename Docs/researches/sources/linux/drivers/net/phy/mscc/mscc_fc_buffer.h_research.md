# Research: sources/linux/drivers/net/phy/mscc/mscc_fc_buffer.h

## Purpose

This header defines the MSCC flow-control buffer register offsets and bitfield helpers used by the VSC85xx MACsec/PTP-capable datapath. It is a declarative register map for enabling TX/RX buffering, pause reaction/generation, PPM rate adaptation, queue layout, and threshold programming.

## Important APIs/Data Structures

- Register offsets include `MSCC_FCBUF_ENA_CFG`, `MSCC_FCBUF_MODE_CFG`, threshold registers, TX control/data queue configuration, RX data queue configuration, and frame-gap compensation.
- Enable bits include `MSCC_FCBUF_ENA_CFG_TX_ENA` and `MSCC_FCBUF_ENA_CFG_RX_ENA`.
- Mode bits control drop behavior, pause reaction, RX/TX PPM rate adaptation, TX control queue enablement, pause generation, and whether received pause contributes to pause generation.
- Field helpers encode TX/RX thresholds, offsets, queue start/end positions, and XON/XOFF thresholds with matching masks.

## Control Flow

The header has no executable control flow. Consumers build 32-bit register values by combining the offset macros, field-prep-style helpers, masks, and enable bits before writing the flow-control buffer CSR/register block.

## Dependencies

It depends on kernel bit macros such as `BIT()` and `GENMASK()` being available through including source files or broader driver headers. It is intended for MSCC driver code that already knows the correct CSR target and access method.

## Integration Points

The definitions are used by MSCC datapath setup code, especially feature blocks that need MAC/MACsec/PTP traffic buffering and pause-frame behavior. It complements `mscc_mac.h` by defining the buffer in front of or around the MAC logic rather than the MAC counters and frame-processing controls themselves.

## Risks

The macros are raw shifts and masks, not type-safe helpers; callers must avoid passing oversized values that overflow adjacent fields. Queue start/end and threshold programming are coupled to hardware memory layout, so inconsistent values can cause packet drops, pause storms, or buffer underruns. Because this file contains only constants, build success does not prove the programmed combinations are valid.

## Test/Build Signals

Build signals are limited to successful compilation of consumers that include the header. Runtime signals should come from the consuming MSCC code: clean datapath initialization, expected pause-frame behavior, no flow-control buffer underrun/overflow symptoms, and stable traffic under rate-adaptation scenarios.
