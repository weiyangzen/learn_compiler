# Research: sources/linux/drivers/scsi/elx/libefc/efc_sm.h

## Purpose
Defines the shared libefc state-machine event vocabulary and declares the generic state-machine helper functions.

## Important APIs/Data Structures
- `enum efc_sm_event` includes common lifecycle events, domain events, nport events, ELS/login events, received ELS events, FCP command events, name-server delay events, and SCSI target-server completion events.
- `EFC_SM_EVENT_NAME` provides the string table initializer used by `efc_sm_event_name`.
- Function declarations: `efc_sm_post_event`, `efc_sm_transition`, `efc_sm_disable`, and `efc_sm_event_name`.

## Control Flow
The enum values are the contract between hardware callbacks, ELS completions, and state handlers. State machines switch on these values to drive domain, nport, node, fabric, and device lifecycle transitions.

## Dependencies
Forward-declares `struct efc_sm_ctx`; the actual context layout is in `efclib.h`. The event set is consumed by all listed libefc C files.

## Integration Points
Mailbox callbacks in `efc_cmds.c`, ELS callbacks in `efc_els.c`, domain/nport callbacks, and SCSI backend completion wrappers all translate external completions into these events. The string table supports trace macros in `efc.h`.

## Risks
`efc_sm_disable` is declared but no definition is visible in the listed `efc_sm.c`, which is a link-risk signal unless provided elsewhere in the broader project. The string table in the listed header does not name every enum member near the end, so logs for omitted valid events may be blank/null depending on use.

## Test/Build Signals
Build and link should verify all declared functions are defined. Runtime logging should be checked for every event used by device/fabric/name-server paths, especially later enum values such as session registration and GIDPT delay.
