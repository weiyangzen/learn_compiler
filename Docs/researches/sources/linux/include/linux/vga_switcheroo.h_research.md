# Research: sources/linux/include/linux/vga_switcheroo.h

## Purpose
Declares the VGA switcheroo subsystem API for hybrid graphics systems. It coordinates discrete/integrated GPU switching, mux control, client registration, audio clients, DDC locking, delayed switches, and power-domain integration.

## Important APIs/Data Structures
Important enums describe handler flags, client power state, and client IDs. Key structures are `vga_switcheroo_handler` and `vga_switcheroo_client_ops`. APIs register/unregister GPU and audio clients, set framebuffer association, register/unregister handlers, query handler flags and client state, lock/unlock DDC, process delayed switches, defer probes, and initialize/finalize PM domain ops. Disabled stubs return no-op or default values.

## Control Flow
GPU drivers register clients and optional callbacks. A platform handler registers mux and power-control operations. Switch requests use handler callbacks to power GPUs, switch display muxes, and coordinate DDC access. Delayed switching can be processed after clients reach safe states.

## Dependencies
Includes `linux/fb.h` and forward-declares PCI devices. It depends on PCI GPU drivers, framebuffer objects, runtime PM, platform mux handlers, and optional audio client participation.

## Integration Points
Used by laptop hybrid graphics support involving DRM drivers, VGA routing hardware, audio-over-GPU devices, and system power-management domains.

## Risks
Switching displays or power while a GPU is active can blank displays or hang hardware. DDC locking must prevent concurrent display-probe access during mux changes. Disabled stubs can hide missing support, so drivers must tolerate default always-on behavior.

## Test/Build Signals
Build signals include switcheroo-enabled and disabled configurations. Runtime tests should cover client registration, mux switching, delayed switch processing, DDC locking, runtime PM domain integration, audio client behavior, and probe deferral.
