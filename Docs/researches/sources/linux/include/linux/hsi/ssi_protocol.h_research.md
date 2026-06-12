# Research: sources/linux/include/linux/hsi/ssi_protocol.h

## Purpose
This header declares SSIP slave support helpers layered on top of HSI clients.

## Important APIs/Data Structures
It has no data structures. APIs include `ssip_slave_get_master`, `ssip_slave_start_tx`, `ssip_slave_stop_tx`, `ssip_reset_event`, `ssip_slave_running`, `ssi_waketest`, and a no-op inline `ssip_slave_put_master`.

## Control Flow
A slave-side user obtains the master HSI client, starts or stops transmit activity, reports reset events, checks whether the slave link is running, and toggles wake testing. The put helper is currently a no-op, so ownership is likely managed elsewhere.

## Dependencies
It includes `linux/hsi/hsi.h` and uses `struct hsi_client`.

## Integration Points
SSIP protocol drivers use this file to coordinate master/slave behavior over the HSI core without exposing controller internals.

## Risks
The no-op put function makes lifetime assumptions implicit; callers must understand whether `ssip_slave_get_master` returns a borrowed or managed reference. TX state and reset events must be serialized with HSI port operations.

## Test/Build Signals
Build SSIP/HSI protocol users. Runtime validation should cover master lookup, start/stop TX transitions, reset event propagation, running-state checks, and wake-test behavior.
