# Research: sources/linux/drivers/net/ethernet/ibm/ehea/ehea_phyp.h

## Purpose

This header defines the eHEA hypervisor ABI surface used by the driver. It contains notification event masks, queue/port control block layouts, selection masks, port speed constants, receive-control flags, EPA mapping helpers, and prototypes for hcall wrappers implemented in `ehea_phyp.c`.

## Important APIs/Data Structures

- Notification masks include `NEQE_EVENT_CODE`, `NEQE_PORTNUM`, `NEQE_PORT_UP`, external-switch bits, and NELR reset masks.
- QP control blocks `struct hcp_modify_qp_cb0`, `struct hcp_modify_qp_cb1`, and `struct hcp_query_ehea` describe query/modify data passed to firmware.
- Port control blocks `struct hcp_ehea_port_cb0` through `struct hcp_ehea_port_cb7` cover MAC/default QPNs, VLAN filters, counters, jumbo/speed controls, receive control, and default unicast QPN.
- `hcp_epas_ctor` and `hcp_epas_dtor` map and unmap firmware-provided register pages.
- The hcall prototypes expose resource allocation, page registration, query/modify, BCMC registration, event reset, and error-data retrieval.

## Control Flow

Higher layers allocate page-sized control blocks, fill or select the relevant category, and pass them to the declared hcall wrappers. Firmware writes results back into these control blocks, and `ehea_main.c` translates them into driver state such as MAC address, speed, duplex, default queue count, and statistics. EPA construction occurs after resource allocation returns physical register-page addresses, and destruction occurs when resources are torn down.

## Dependencies

The header depends on Linux delay support, PowerPC hypervisor call definitions, `ehea.h`, and `ehea_hw.h`. It assumes IBM eHEA firmware uses the documented register bit positions and that `PAGE_MASK`/`PAGE_SIZE` match the mapping behavior expected by `hcp_epas_ctor`.

## Integration Points

`ehea_phyp.c` implements all declared hcall wrappers and uses the control block definitions for register packing. `ehea_main.c` allocates and interprets the port/adapter control blocks, event bits, and speed constants. `ehea_qmr.c` relies on the resource allocation, registration, and free prototypes for queues and memory regions.

## Risks

The control block layouts and selection masks are firmware ABI definitions; changing field order or mask values breaks hypervisor communication. `hcp_epas_ctor` maps a page-aligned physical address and then applies an offset, so incorrect page-size assumptions could produce invalid MMIO pointers. Event and port-speed constants must stay consistent with the parsing and ethtool mapping in `ehea_main.c` and `ehea_ethtool.c`.

## Test/Build Signals

Build signals are successful compilation of all eHEA files using these structs and prototypes. Runtime signals include correct link-event parsing, port speed reporting, default QP discovery, queue resource mapping through EPAs, successful BCMC registration, and event reset through `ehea_h_reset_events`.
