# Research: sources/linux/drivers/tty/ipwireless/hardware.h

## Purpose
This header declares the hardware-layer interface for the IPWireless 3G PCMCIA driver. It hides `struct ipw_hardware` internals and exposes lifecycle, interrupt, modem-control, packet-send, network-association, and hardware-initialization functions.

## Important APIs/data structures
It forward-declares `struct ipw_hardware` and `struct ipw_network`. It defines modem-control bit masks for CTS, DCD, DSR, RI, DTR, and RTS. Public functions include `ipwireless_hardware_create()`, `ipwireless_hardware_free()`, `ipwireless_interrupt()`, `ipwireless_set_DTR()`, `ipwireless_set_RTS()`, `ipwireless_send_packet()`, `ipwireless_associate_network()`, `ipwireless_stop_interrupts()`, `ipwireless_init_hardware_v1()`, `ipwireless_init_hardware_v2_v3()`, and `ipwireless_sleep()`.

## Control flow
Callers create hardware state, initialize it for detected card generation, associate a network layer, register the interrupt handler, send data/control packets, and eventually stop interrupts and free state. Packet completion is reported through a callback supplied to `ipwireless_send_packet()`.

## Dependencies
It depends on Linux types, scheduler declarations, and interrupt declarations. The concrete implementation is in `hardware.c`, with network interaction through `struct ipw_network`.

## Integration points
The main PCMCIA/device layer should call the initialization and interrupt APIs. The network/tty layer uses send and modem-control APIs and receives notifications through callbacks from the associated network object.

## Risks
The opaque hardware pointer means callers must respect lifecycle order; sending or setting control lines after stop/free would be invalid. Channel indexes must match `NO_OF_IPW_CHANNELS` expectations in the implementation.

## Test/build signals
Build signals are successful inclusion by the driver's main/network/tty code and matching prototypes with `hardware.c`. Runtime signals include interrupt dispatch, DTR/RTS changes, packet send callbacks, and clean teardown without post-stop callbacks.
