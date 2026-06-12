# Research: sources/linux/include/xen/interface/io/tpmif.h

## Purpose
This header defines the Xen virtual TPM I/O shared-page interface, version 2. It specifies the XenBus open/close handshake and the shared page state machine for TPM request, response, and cancellation.

## Important APIs/Data Structures
`enum vtpm_shared_page_state` defines `VTPM_STATE_IDLE`, `VTPM_STATE_SUBMIT`, `VTPM_STATE_FINISH`, and `VTPM_STATE_CANCEL`. `struct vtpm_shared_page` contains request/response `length`, `state`, `locality`, padding, `nr_extra_pages`, and a flexible array of extra page grant IDs.

## Control Flow
Device open starts with both sides initializing, frontend publishing `ring-ref`, `event-channel`, and `feature-protocol-v2`, backend mapping and validating, then both sides moving to connected. For data flow, frontend changes state to `SUBMIT` or `CANCEL`; backend changes state to `IDLE` or `FINISH`. Close transitions through closing/closed and backend unmaps resources.

## Dependencies
The header is self-contained aside from fixed-width integer types and XenBus state conventions. Extra pages are grant IDs, tying the payload extension mechanism to grant-table sharing.

## Integration Points
It integrates with XenBus feature negotiation, event channels, grant mappings, and vTPM backend processing. The `locality` field carries TPM locality for the current request.

## Risks
Only one side may write each state subset; violating that ownership can race or lose cancellations. Long packets depend on `nr_extra_pages` and grant IDs being valid. The frontend and backend must both verify protocol v2 support before assuming this layout.

## Test/Build Signals
Build signals are struct and enum availability. Runtime tests should cover open negotiation, normal submit/finish/idle flow, cancellation, long packet extra pages, locality propagation, and close/unmap behavior.
