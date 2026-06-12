# Research: sources/linux/sound/firewire/cmp.c

## Purpose
This file implements IEC 61883-1 Connection Management Procedures for FireWire audio drivers that need to reserve isochronous resources and edit device plug control registers.

## Important APIs/Data Structures
`cmp_connection_init()`, `reserve()`, `establish()`, `break()`, `release()`, and `destroy()` manage `struct cmp_connection`. PCR/MPR bit masks encode speed, channel, connection count, online status, and oPCR overhead ID. `pcr_modify()` performs compare-swap loops on iPCR/oPCR registers.

## Control Flow
Initialization reads iMPR/oMPR, validates plug index, initializes ISO resources, and records max speed. Reservation allocates FireWire channel/bandwidth. Establishment compare-swaps iPCR or oPCR from unused online state to one point-to-point connection on the allocated channel. Break clears connection bits. Release frees ISO resources.

## Dependencies
The file depends on FireWire transactions, FireWire constants, ISO resource helpers, device logging, mutex guards, and `cmp.h`.

## Integration Points
BeBoB streams use CMP connections for both input and output plugs. Other FireWire audio drivers can reuse the exported symbols.

## Risks
PCR compare-swap can race other controllers or bus resets. Connection establishment fails when plugs are already in use or offline. `cmp_connection_break()` logs but still marks disconnected if the clear transaction fails.

## Test/Build Signals
Build exports all CMP symbols. Runtime signals include successful channel/bandwidth allocation, no “plug is already in use” errors, and clean connection teardown before resource release.
