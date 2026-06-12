# Research: sources/linux/drivers/usb/c67x00/c67x00-sched.c

## Purpose
This file implements the Cypress C67X00 host-controller transfer scheduler. It translates Linux USB URBs into C67X00 transfer descriptors, fits them into per-frame bandwidth and on-chip memory limits, submits TD chains to the Serial Interface Engine, and completes URBs after hardware updates TD status.

## Important APIs and Data Structures
The public HCD-facing entry points are `c67x00_urb_enqueue()`, `c67x00_urb_dequeue()`, `c67x00_endpoint_disable()`, `c67x00_sched_kick()`, `c67x00_sched_start_scheduler()`, and `c67x00_sched_stop_scheduler()`. `struct c67x00_ep_data` stores per-endpoint queues, device references, and next periodic frame state. `struct c67x00_td` mirrors the 12-byte hardware TD layout plus software tracking for URB, data pointer, endpoint, pipe, and stage metadata. `struct c67x00_urb_priv` attaches root-port, isochronous packet index, status, and endpoint data to each URB.

## Control Flow
URB enqueue allocates private state, links the URB into the USB core endpoint list, allocates or reuses endpoint data, initializes control or isochronous scheduling state, and kicks the scheduler. The scheduler work item waits for hardware to finish the current TD chain, parses completed TDs, gives back completed or failed URBs, builds a new frame in isochronous, interrupt, control, then bulk order, writes TDs and OUT data to C67X00 memory, and arms the SIE with the TD base address. Completion handling updates actual lengths, control setup/data/status stages, data toggles, isochronous frame descriptors, and short-packet pipe clearing.

## Dependencies
The scheduler depends on `c67x00.h` register and memory layout definitions, `c67x00-hcd.h` host-controller state, Linux USB HCD and URB APIs, kernel lists, workqueues, completions, spinlocks, and low-level HPI/SIE helpers such as `c67x00_ll_write_mem_le16()`, `c67x00_ll_read_mem_le16()`, and `c67x00_ll_husb_set_current_td()`.

## Integration Points
The file is the bridge between USB core HCD callbacks and the C67X00 low-level memory/register layer. It enables SOF/EOP interrupts when URBs are active, disables them when no URBs remain, wakes endpoint-disable waiters after TD lists drain, and maintains `usb_host_endpoint.hcpriv` for endpoint lifetime and toggle repair.

## Risks
Frame wraparound, per-frame bandwidth accounting, and the small C67X00 TD/data memory windows are central correctness constraints. Control-transfer stage is stored in `urb->interval`, so misuse of that field outside this scheduler would be hazardous. URB dequeue clears TD backpointers while hardware may still be progressing, making toggle repair and NULL URB checks important. Isochronous scheduling assumes `URB_ISO_ASAP`, and bandwidth failure is treated as an expected scheduling limit rather than a fatal controller error.

## Test and Build Signals
Build coverage requires the C67X00 HCD sources and USB host stack. Runtime signals include successful enumeration through control transfers, correct bulk and interrupt completion under short packets and NAKs, isochronous frame descriptor status updates, endpoint disable returning only after queued transfers drain, and no warnings about non-empty TD lists during normal scheduler operation.
