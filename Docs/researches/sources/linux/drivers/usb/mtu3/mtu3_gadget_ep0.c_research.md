# Research: sources/linux/drivers/usb/mtu3/mtu3_gadget_ep0.c

## Purpose
This file implements endpoint zero control-transfer handling for MTU3 gadget mode. EP0 uses PIO and an explicit state machine rather than QMU DMA.

## Important APIs and Data Structures
It uses `enum mtu3_g_ep0_state`, the dummy `mtu->ep0_req`, `mtu->setup_buf`, and `mtu3_ep0_ops`. Internal helpers handle FIFO reads/writes, stalls, status stage completion, standard request processing, test mode, SET_SEL, GET_STATUS, feature requests, and setup forwarding.

## Control Flow
`mtu3_ep0_isr()` acknowledges EP0 interrupts, clears sent stalls, and dispatches based on EP0 state. SETUP packets are read from FIFO, standard requests are handled locally when required, and unsupported or class/vendor requests are forwarded to the gadget driver. IN data is written to FIFO packet by packet; OUT data is read into the queued request. Delayed status is supported by deferring the status stage until a later EP0 queue.

## Dependencies
The file depends on USB chapter 9 request definitions, composite gadget semantics, MTU3 register fields, polling helpers, trace/debug hooks, and request completion from `mtu3_gadget.c`.

## Integration Points
`mtu3_core.c` calls `mtu3_ep0_isr()` from the device IRQ. `mtu3_gadget.c` installs `mtu3_ep0_ops` on the control endpoint and shares request allocation/completion helpers. Gadget drivers receive delegated setup requests through their `setup()` callback.

## Risks
EP0 state transitions are timing-sensitive and occur under `mtu->lock`, with deliberate unlock around gadget setup callbacks. Incorrect status-stage handling can stall enumeration. Test packet mode writes directly to FIFO and may require platform restart after test mode, as noted in code.

## Test and Build Signals
Runtime signals include successful enumeration, SET_ADDRESS and SET_CONFIGURATION state transitions, GET_STATUS responses, endpoint halt feature handling, SET_SEL and delayed-status support, control IN/OUT data transfer completion, correct stall recovery, and USB2 test-mode entry when requested.
