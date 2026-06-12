# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_masks.h

## Purpose
This header defines the bitfield layout for the low MME control register block. It is the companion to the raw address macros in `dcore0_mme_ctrl_lo_regs.h`, letting driver code encode commands and decode status/synchronization/control registers without hard-coded shifts.

## Important APIs/Data Structures
The important API surface is the large set of `*_SHIFT` and `*_MASK` constants. The file covers status bits such as AGU/EU/AP/QM readiness, command composition bits such as `COPY_AND_INC` and descriptor selection, sync-object fields, rate-limiter controls, protocol knobs, EU/SBTE/AGU counters, and other control words mirrored in the main register header.

## Control Flow
There is no runtime flow inside the header, but it drives all higher-level control flow around this IP. Software composes writes by shifting values into fields defined here and later reads status/perf/control registers back through the same masks to decide whether the MME is idle, ready, stalled, or synchronized.

## Dependencies
There are no include dependencies. The semantic dependency is a one-to-one mapping with `dcore0_mme_ctrl_lo_regs.h`; these masks are only useful when paired with code that writes or reads the corresponding addresses.

## Integration Points
The closest integration point is `dcore0_mme_ctrl_lo_regs.h`, with additional ties to the non-tensor, tensor, and AXUSER descriptor slices because those settings are ultimately consumed through the command/control protocol described here.

## Risks
Bitfield drift is the primary risk. If this auto-generated mask set does not match the silicon revision or the consuming code uses the wrong field width, bugs can look like random hardware behavior. Overlapping or stale masks would be especially hard to diagnose.

## Test/Build Signals
Build signals include successful macro use in compile-time register helpers. Runtime signals are read/modify/write tests that can set fields, observe expected status transitions, and confirm that decoded values round-trip correctly through the masks.

