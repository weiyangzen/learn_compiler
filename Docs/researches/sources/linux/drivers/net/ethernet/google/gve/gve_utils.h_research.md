# Research: sources/linux/drivers/net/ethernet/google/gve/gve_utils.h

## Purpose
Declares the shared utility API used across the GVE driver for notification block queue binding, RX copy helpers, page reference bias maintenance, and NAPI lifecycle management.

## Important APIs/Data Structures
The header exposes TX/RX block helpers, `gve_rx_copy_data`, `gve_rx_copy`, `gve_dec_pagecnt_bias`, `gve_add_napi`, and `gve_remove_napi`. It includes `linux/etherdevice.h` and `gve.h`, so callers get the GVE private, ring, notify-block, and RX page-info type declarations.

## Control Flow
This file has no executable control flow. It defines the compile-time contract between implementation files and callers: queue setup code can test/add/remove rings from notify blocks, RX code can materialize skbs from page-backed buffers, and lifecycle code can attach or detach NAPI around IRQ state.

## Dependencies
Depends on Linux Ethernet definitions and the local GVE core header. It is implemented by `gve_utils.c` and consumed by GVE queue, RX, and DQO TX code.

## Integration Points
Acts as the include boundary for utility routines used by `gve_tx_dqo.c` and other GVE implementation files that need queue/notification and RX copy support.

## Risks
Prototype drift would break multiple GVE compilation units. Because the header includes `gve.h`, it also inherits any dependency churn or include-order sensitivity from the core driver definitions.

## Test/Build Signals
Successful GVE compilation is the main signal. Sparse/compiler diagnostics would catch prototype mismatches and missing type declarations.
