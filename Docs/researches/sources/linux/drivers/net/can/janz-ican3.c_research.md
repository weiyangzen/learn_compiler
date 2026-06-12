# Research: sources/linux/drivers/net/can/janz-ican3.c

## Purpose
`janz-ican3.c` is the SocketCAN driver for Janz MODULbus VMOD-ICAN3 CAN modules. The hardware presents paged dual-port memory (DPM), control registers, firmware-managed message queues, and a fast CAN frame interface. The driver resets and negotiates firmware modes, translates between Linux CAN frames and ICAN3 descriptors, manages software echo skb queues, reports SJA1000-derived CAN errors, exposes termination/firmware sysfs attributes, and registers a platform netdev.

## Important APIs/Data Structures
- DPM constants define 256 pages of 256 bytes, old/new/fast host queue pages, descriptor ownership bits, message specs, inquiry subcommands, firmware control commands, ICAN3 CAN frame flags, SJA1000 status/error bits, and queue sizes.
- `enum ican3_fwtype` distinguishes ICANOS firmware from CAL/CANopen firmware because bus state and error commands differ.
- `struct ican3_dpm_control` maps page window, interrupt, and reset control bytes.
- `struct ican3_dev` embeds `can_priv`, netdev/NAPI, module number, mapped control/DPM regions, IRQ, completions for inquiry responses, bus error counters, firmware info/type, interface type, echo skb queue, DPM page lock, fast queue cursors, and first free DPM page.
- `struct ican3_msg`, `struct ican3_new_desc`, and `struct ican3_fast_desc` represent firmware control messages and fast CAN descriptors.
- `ican3_netdev_ops`, `ican3_ethtool_ops`, and `ican3_bittiming_const` connect the device to SocketCAN.

## Control Flow
Probe requires `janz_platform_data` with a module number. It allocates the CAN netdev, initializes NAPI, echo queue, lock, and completions, installs sysfs groups and CAN callbacks, gets IRQ and two memory resources, maps DPM and control registers, disables module interrupts, requests the shared IRQ, enables NAPI, starts the module firmware, and registers the CAN device.

Module startup is multi-stage. `ican3_reset_module()` disables interrupts, resets the hardware, waits for the target-running byte to toggle, and resets DPM allocation. `ican3_startup_module()` reads the firmware stamp, identifies firmware type, enables interrupts, sends connect, initializes and switches to the new host interface, enables termination and bus error reporting, initializes and switches to the fast host interface, and configures accept-all ID filters.

Open and stop only bring the CAN bus online/offline through firmware. `ican3_open()` calls `open_candev()`, sends bus-on configuration with current bit timing, marks the state active, and starts the queue. `ican3_stop()` stops the queue, marks stopped, sends bus-off, purges outstanding echo skbs, and closes the CAN layer.

TX uses fast DPM descriptors. `ican3_xmit()` holds `mod->lock` while checking descriptor availability, paging the DPM window, copying the descriptor control byte, converting the Linux CAN frame into ICAN3 extended-format descriptor data, pushing a software echo skb, setting `DESC_IVALID`, interrupting the microcontroller, toggling `DESC_VALID`, advancing the fast TX cursor, and stopping the queue if no descriptor remains.

RX and control processing are NAPI-driven. The IRQ line is inverted: the handler treats a set bit in `int_disable` as no interrupt, otherwise it clears the microcontroller interrupt, disables more interrupts for this module, and schedules NAPI. `ican3_napi()` first drains firmware control messages with `ican3_recv_msg()`/`ican3_handle_message()`, then drains fast CAN descriptors with `ican3_recv_skb()` up to budget, completes NAPI if below budget, wakes TX when descriptors are available, and reenables module interrupts.

`ican3_recv_skb()` reads a fast descriptor under the DPM page lock, returns if not valid, allocates a CAN skb, converts ICAN3 descriptor layout to Linux CAN format, handles hardware echo by matching against the queued echo skb, updates TX or RX stats, submits received frames, toggles `DESC_VALID` to return ownership, advances the RX cursor, and returns.

Control messages handle firmware ID/version, lost messages, CAN event indications, inquiry responses, and CAL/CANopen NMT slave indications. `ican3_handle_cevtind()` maps SJA1000-like error status into CAN error frames, bus-off handling, warning/passive state transitions, bus error counter data, and bus error reporting reenablement. Inquiry responses complete waiters for termination and bus error counter reads.

## Dependencies
- Linux platform device/resource APIs, Janz MODULbus platform data/register definitions, IO remapping, IRQ handling, NAPI, skb queues, completions, spinlocks, sysfs attributes, and module platform driver support.
- SocketCAN core APIs: CAN netdev allocation/registration/open/close, bit timing constants, CAN error skb allocation, bus-off notification, echo skb creation/timestamping semantics, and CAN DLC helpers.
- Firmware protocols implemented by the module: old/new host interfaces, fast DPM queues, ICANOS commands, and CAL/CANopen LMTS/NMTS commands.

## Integration Points
- Platform driver name and alias are `janz-ican3`; binding depends on parent Janz platform code supplying `janz_platform_data` and two memory resources.
- Sysfs attributes `termination` and `fwinfo` are attached to the netdev.
- Standard SocketCAN userspace configures bit timing, one-shot, triple-sampling, bus error reporting, and restart behavior.
- Firmware event messages are the bridge between hardware/SJA1000 state and Linux CAN error reporting.

## Risks
- DPM is paged; any access that changes the current page must hold `mod->lock`. Missing lock coverage can read/write the wrong page.
- TX completion is inferred by matching hardware-looped RX frames against a software echo queue because the hardware lacks explicit TX-done notifications.
- Firmware type changes command formats for bus state and bus error configuration; wrong detection breaks open/stop/error reporting.
- Error handling re-enables bus error interrupts after each bus error because firmware disables them automatically.
- `ican3_remove()` unregisters via `unregister_netdev()` rather than `unregister_candev()`, which may be intentional legacy style but is a maintenance detail to preserve carefully.
- Probe enables NAPI before firmware startup and registration; failures must disable NAPI and interrupts in the correct order.

## Test/Build Signals
- Builds as a GPL platform driver with alias `platform:janz-ican3`.
- Compile-sensitive dependencies include Janz platform headers, NAPI weight APIs, sysfs attribute APIs, and CAN echo skb helper behavior.
- Runtime validation should cover probe/reset firmware stamp detection, bus on/off for both firmware types, TX/RX traffic, echo matching, queue stop/wake under descriptor exhaustion, termination sysfs read/write, firmware info sysfs read, bus error reporting, bus-off handling, and lost-message reporting.
