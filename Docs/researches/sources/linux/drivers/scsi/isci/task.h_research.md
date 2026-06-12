# Research: sources/linux/drivers/scsi/isci/task.h

## Purpose
Declares the ISCI task-management interface shared between the ISCI request/core code and the libsas-facing task implementation.

## Important APIs/Data Structures
Defines `ISCI_TERMINATION_TIMEOUT_MSEC`, `enum isci_tmf_function_codes`, and `struct isci_tmf`. `struct isci_tmf` carries the completion pointer, protocol, LUN, managed I/O tag, TMF opcode, status, and a response union for SSP response IUs, SATA device-to-host FIS data, or raw response bytes. The header declares task execution, abort, reset, query, completion, and SSP TMF accessor functions.

## Control Flow
This header does not implement task state transitions, but it establishes the data contract used by `task.c`: callers initialize a TMF, task execution fills protocol-specific request state, completion copies response data into the union and signals `complete`, and libsas-facing handlers consume the resulting status.

## Dependencies
Depends on `<scsi/sas_ata.h>` for SAS/SATA protocol and FIS definitions, `host.h` for `struct isci_host`, SSP response definitions, Linux endian helpers, and ISCI request declarations.

## Integration Points
Included by ISCI task, request, and host-facing code that needs to submit or inspect TMFs. The prototypes form part of the ISCI low-level driver glue used by libsas callbacks and SCI core completions.

## Risks
The response union assumes callers interpret the buffer according to `proto`; mixing SATA and SSP interpretation would produce misleading status. `complete` is a borrowed pointer to a stack completion in the executor, so completion must not outlive the active TMF request. The comment notes the union must remain last because one member ends in a flexible-array-like response layout.

## Test/Build Signals
Compile coverage should include both SSP and SATA task-management paths. Runtime signals are correct debug output from `isci_print_tmf`, valid SSP response copying, SATA FIS copying, and no use-after-completion under TMF timeout or device removal.
