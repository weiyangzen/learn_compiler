# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h

## Purpose

This header maps DCN 1.0 display interrupt names to interrupt-vector source IDs and context IDs. It is a numeric contract between DCN hardware interrupt generation and AMDGPU display interrupt handling.

## Important APIs/Data Structures

- Macros follow `DCN_1_0__SRCID__NAME` and, where needed, `DCN_1_0__CTXID__NAME`.
- Source IDs cover I2C/DDC events, DCCG/DMU/DIO/DCP/OTG/HUBP/DMCU/DMCUB events, page flips, vertical updates, power-gating events, audio events, underflow, CRC, cursor, and performance counters.
- Context IDs disambiguate multiple events sharing a source ID, such as DDC channels, OTG instances, power domains, and DMCUB outbox priorities.

## Control Flow

There is no control flow. Interrupt setup and dispatch code compares hardware IV entries against these constants, then routes the event to the matching display interrupt handler. Shared source IDs require a context-ID check.

## Dependencies

The file has no includes. It depends on the hardware interrupt table for DCN 1.0 and on consumers using the same source/context encoding.

## Integration Points

AMDGPU DC interrupt service code, display manager event handling, page-flip completion, vblank/vupdate handling, AUX/I2C transactions, DMCU/DMCUB messaging, and display power-domain transitions rely on these values.

## Risks

Many events share source IDs and differ only by context, so incomplete matching can route interrupts incorrectly. Numeric mistakes can break page flip, vblank, hotplug-adjacent I2C, or power-gating flows without compile-time errors. The large generated macro set is also prone to drift from newer DCN versions.

## Test/Build Signals

Build signal: DCN 1.0 interrupt code should resolve every referenced `SRCID` and `CTXID`. Runtime signal: page flips, vblank/vupdate interrupts, I2C completions, and DMCUB outbox events should arrive with expected source/context pairs. Failure signal: lost flips, stuck AUX transactions, interrupt storms, or unhandled IV entries.
