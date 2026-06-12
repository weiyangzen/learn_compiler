# Research: sources/linux/drivers/s390/scsi/zfcp_ext.h

## Purpose

`zfcp_ext.h` is the cross-translation-unit interface for the zfcp driver. It declares externally visible functions and global objects from adapter management, ccw binding, debug tracing, ERP, FC services, FSF commands, QDIO, SCSI integration, sysfs, and unit management.

## Important APIs and Data Structures

The file declares adapter and port management APIs such as `zfcp_adapter_enqueue()`, `zfcp_adapter_unregister()`, and `zfcp_port_enqueue()`. It exposes debug feature writers, all ERP reopen/shutdown/status functions, FC discovery and BSG functions, FSF command constructors and helpers, QDIO setup/open/send/close helpers, SCSI host integration functions, sysfs attribute groups, and unit add/remove/find helpers.

It also declares `enum zfcp_fsf_print_fmt` for FC Endpoint Security string formatting and global objects such as `zfcp_ccw_driver`, `zfcp_fc_req_cache`, `zfcp_fsf_qtcb_cache`, `zfcp_scsi_transport_template`, and `zfcp_transport_functions`.

## Control Flow

This header has no runtime control flow, but it defines the driver call graph. Lower layers expose queue and FSF operations upward; higher layers expose recovery, SCSI, FC discovery, and sysfs operations laterally. Implementation files include this header when they need to call across zfcp module boundaries without pulling in private implementation details.

## Dependencies

It includes Linux types and sysfs headers, FC ELS definitions, and the local `zfcp_def.h` and `zfcp_fc.h` headers. Because `zfcp_def.h` itself includes several zfcp headers, this declaration file participates in a dense circular-looking include graph that is controlled by include guards.

## Integration Points

Every listed C file uses declarations from this header either directly or through included local headers. QDIO invokes ERP and FSF request ID handling. FSF invokes ERP, FC, SCSI, QDIO, and debug functions. ERP invokes QDIO, FSF, FC, SCSI, and adapter reference helpers. FC invokes FSF CT/ELS command functions and adapter/port lookup helpers.

## Risks

This file can become a dumping ground for module-wide declarations. Any signature mismatch between declarations and definitions breaks the build. Because it exposes many subsystem boundaries, changing a function contract here often requires auditing several layers. The include graph can hide dependencies and make forward declaration cleanup difficult.

## Test and Build Signals

The primary build signal is a clean full zfcp build with no conflicting declarations. Runtime integration signals are indirect: adapter probe/remove, QDIO setup, ERP recovery, FSF command completion, FC BSG jobs, sysfs operations, and SCSI I/O all validate that the declarations match the implementation contracts.
