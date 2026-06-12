# Research: sources/linux/drivers/usb/gadget/udc/fsl_qe_udc.h

## Purpose
`fsl_qe_udc.h` is the private hardware and driver-state header for the Freescale QE/CPM USB device controller driver. It defines controller register bit masks, endpoint and bus-mode constants, EP0 state values, frame/status flags, buffer descriptor flags, and the core private data structures used by `fsl_qe_udc.c`.

## Important APIs and Data Structures
Hardware constants cover SoC type (`PORT_CPM`, `PORT_QE`), endpoint limits, EP0 max size, control payload limit, RX/TX BD ring lengths, CRC sizing, endpoint directions, USB mode bits, slave address mask, endpoint register fields, transaction types, transmit/receive handshake state, command register bits, event/mask bits, idle/SOF/frame masks, and bus mode bits.

Parameter RAM layouts are `struct usb_device_para` and `struct usb_ep_para`, which mirror QE/CPM USB device and endpoint parameter blocks in MURAM. `struct qe_frame` abstracts a received or transmitted USB frame with data pointer, length, status, info flags, private data, and list node. Inline helpers `qe_frame_clean()` and `qe_frame_init()` reset frame contents.

Driver objects are `struct qe_req`, `struct qe_ep`, and `struct qe_udc`. Requests wrap `usb_request` with queue linkage, endpoint pointer, and mapping state. Endpoints wrap `usb_ep` with request queue, UDC/gadget backpointers, RX/TX BD pointers, RX/TX frame buffers, DMA tracking, direction/endpoint/type state, data toggle, setup/tasklet flags, transmit progress, and optional DMA/timer fields. The UDC embeds `usb_gadget`, gadget driver pointer, endpoint array, EP0 setup buffer, MURAM parameter pointers, USB/EP0 state, zero/status buffers, IRQ/registers, RX tasklet, and remove completion.

BD status flags define transmit readiness, wrap, interrupt, last, CRC, confirm, PID, and error bits, plus receive empty/wrap/interrupt/last/first/PID/error bits. CPM command encodings define stop/restart TX operations.

## Control Flow
The header itself contains only inline frame initialization helpers, but it defines the state variables used by runtime control flow. `fsl_qe_udc.c` uses EP0 states (`WAIT_FOR_SETUP`, `DATA_STATE_XMIT`, `DATA_STATE_NEED_ZLP`, `WAIT_FOR_OUT_STATUS`, `DATA_STATE_RECV`) to sequence setup, data, and status phases. Endpoint state values (`EP_STATE_IDLE`, `EP_STATE_NACK`, `EP_STATE_STALL`) drive NACK/stall handling. Frame info bits track PID, setup/status, ZLP, token direction, and host/device semantics. BD flags drive RX/TX ring scanning, recycling, and completion.

## Dependencies
The header assumes Linux USB gadget types, list heads, tasklets/timers/completions, DMA address types, spinlocks, and Freescale QE/CPM types such as `struct qe_bd` and `struct usb_ctlr` from included architecture headers in the C file. It also assumes big-endian hardware access in the implementation because the parameter and BD fields are programmed through `in_be*()` and `out_be*()` helpers.

## Integration Points
The integration boundary to the gadget core is `struct usb_gadget`, `struct usb_ep`, and `struct usb_request` embedded in private objects. The integration boundary to hardware is MURAM parameter RAM, RX/TX BD rings, USB controller registers, and CPM/QE command encodings. Endpoint naming and capability setup in the C file use constants from this header to expose EP0 plus three configurable endpoints.

## Risks
Many constants encode hardware ABI. Incorrect BD ring lengths, wrap bits, parameter block alignment, max packet calculations, or event masks can break enumeration or data movement. The `ep_index()`, `ep_maxpacket()`, and `ep_is_in()` macros assume endpoint descriptors are valid except for EP0 direction state, so callers must avoid using them before endpoint setup. Frame info/status flags overlap multiple protocol concepts and must be interpreted consistently. The fixed `USB_MAX_ENDPOINTS` value limits the driver to four pipes and must match hardware and endpoint arrays.

## Test and Build Signals
Build signals include successful compilation of `fsl_qe_udc.c` with these structure definitions and architecture-provided QE/CPM types. Runtime signals include correct MURAM parameter programming, RX/TX BD wrap behavior, EP0 state transitions, endpoint NACK/stall transitions, frame PID toggle handling, and interrupt status decoding using the event and BD masks declared here.
