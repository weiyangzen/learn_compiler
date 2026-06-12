# Research: sources/linux/drivers/scsi/lpfc/lpfc_crtn.h

## Purpose

`lpfc_crtn.h` is a central LPFC prototype header. It declares cross-file functions, exported templates, event constants, and subsystem entry points used throughout the driver. For this work item, its relevant role is exposing the BSG entry points implemented in `lpfc_bsg.c` and declaring the SLI, mailbox, node, RAS, congestion, reset, debug, and DMA helpers that BSG code calls.

## Important APIs and Data Structures

- Type declarations:
  - `typedef int (*node_filter)(struct lpfc_nodelist *, void *);`
  - forward declarations for `struct fc_rport` and `struct fc_frame_header`
- BSG support declarations:
  - `lpfc_bsg_request()`
  - `lpfc_bsg_timeout()`
  - `lpfc_bsg_ct_unsol_event()`
  - `lpfc_bsg_ct_unsol_abort()`
- Mailbox command builders and issue paths include link, topology, config, RPI/VPI/VFI, congestion, read object, SLI4 config, and timeout helpers.
- IOCB/WQE and SLI operations include IOCB allocation/release, issue, wait, abort, cancellation, ring buffer post/get, transmit sequence prep, generic request prep, mailbox issue, and selective reset.
- Discovery and node lifecycle declarations include node lookup, reference counting, enqueue/dequeue, state transitions, ELS issue and completion handlers, and CT/FDMI/name-server functions.
- Adapter lifecycle declarations include config, online/offline, HBA reset, interrupt handlers, polling, memory allocation/free, queue setup, and sysfs/debugfs hooks.
- RAS declarations expose firmware-log initialization, setup, stop, and support-check functions.
- NVMe/NVMET and VMID declarations expose the driver’s broader FC/NVMe integration surfaces.

## Control Flow

This header has no executable control flow. It defines link-time contracts between LPFC compilation units. In the BSG path, the flow is:

- The FC transport or driver registration code can reference `lpfc_bsg_request()` and `lpfc_bsg_timeout()` because they are declared here.
- The unsolicited receive path can call `lpfc_bsg_ct_unsol_event()` and `lpfc_bsg_ct_unsol_abort()`.
- `lpfc_bsg.c` can call SLI, mailbox, node, reset, RAS, congestion, and debug helpers because their prototypes are declared here.

The file is organized roughly by driver area: mailbox/link setup, discovery/ELS/CT, port lifecycle, SLI and interrupt handling, memory and DMA, BSG/SGIOv4, SR-IOV, RAS, NVMe/NVMET, and VMID.

## Dependencies

`lpfc_crtn.h` depends on the LPFC type universe being visible before inclusion: `struct lpfc_hba`, `struct lpfc_vport`, `LPFC_MBOXQ_t`, `struct lpfc_iocbq`, SLI queue/ring types, node types, debug/event types, RAS types, and many hardware mailbox structures. It also references kernel/SCSI types such as `struct Scsi_Host`, `struct fc_rport`, `struct timer_list`, `irqreturn_t`, `spinlock_t`, `dma_addr_t`, and `struct attribute_group`.

## Integration Points

- `lpfc_bsg.c` includes this header for helper prototypes and exports its own BSG entry points through it.
- Other LPFC source files use this header as the shared declaration point for mailbox, SLI, discovery, FCP, NVMe, debugfs, RAS, congestion management, and VMID functions.
- External driver registration surfaces are declared here, including SCSI host templates, FC transport templates, sysfs attribute groups, and module-level configuration variables.
- The BSG integration block sits beside lower-level SLI queue functions, reflecting that BSG timeout and CT response handling interact directly with ring queues, IOCB issue, and abort logic.

## Risks

- As a broad prototype hub, stale declarations can compile on some configurations but fail or miscompile when function signatures change elsewhere.
- The header couples many subsystems. Adding includes or definitions here can increase rebuild scope and circular dependency risk.
- Public declarations for internal helpers blur ownership boundaries; call sites can grow across subsystems without local invariants being obvious.
- BSG declarations rely on `struct bsg_job`, `struct hbq_dmabuf`, and LPFC ring types being known through include ordering. Include-order regressions would show up as incomplete type or implicit declaration errors.
- Function prototype drift around DMA, mailbox, and SLI helpers is especially risky because incorrect signatures can corrupt pointers or command state in low-level driver paths.

## Test and Build Signals

- The primary signal is a full LPFC driver build with warnings treated seriously, especially prototype mismatch, missing declaration, and incompatible pointer warnings.
- BSG-specific build signals include successful references to `lpfc_bsg_request()`, `lpfc_bsg_timeout()`, `lpfc_bsg_ct_unsol_event()`, and `lpfc_bsg_ct_unsol_abort()`.
- Integration tests should exercise code paths that cross this header’s declared boundaries: BSG mailbox passthrough, SLI IOCB issue/abort, CT unsolicited events, RAS firmware logging, congestion-buffer reporting, and reset/diagnostic flows.
- Header hygiene checks should watch for unnecessary dependencies and ensure new functions are declared in the narrowest practical header rather than expanding this central surface by default.
