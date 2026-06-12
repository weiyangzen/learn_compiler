# Research: sources/linux/drivers/usb/gadget/function/u_ncm.h

## Purpose
This header defines option state for the USB CDC Network Control Model gadget function.

## Important APIs and Data Structures
`struct f_ncm_opts` embeds a USB function instance, stores the associated `net_device`, tracks bind count, owns a configfs interface group, a Microsoft OS descriptor, a 16-byte extended compatible ID string, mutex/refcount state, and `max_segment_size`.

## Control Flow
The NCM function allocates this options object, configfs updates network and OS-descriptor attributes while locked, and bind/unbind use `bind_count` to coordinate netdev registration and descriptor lifetime. `max_segment_size` feeds NCM transfer/bundle limits in the implementation.

## Dependencies
The header depends on USB composite declarations and, through members, configfs, USB OS descriptor, and netdevice types provided by included or surrounding implementation headers.

## Integration Points
`f_ncm.c` uses this struct with `u_ether.c` for the shared network data path. NCM-specific descriptor generation and fixed-size NTB framing consume the OS descriptor fields and maximum segment size.

## Risks
NCM transfer sizing is sensitive to `max_segment_size`; mismatches with host or endpoint limits can break throughput or compliance. Bind count mistakes can double-register the netdev. OS descriptor fields must remain valid for configfs and Windows-compatible enumeration paths.

## Test and Build Signals
Build signal is NCM function compilation. Runtime signals include configfs NCM instance creation, OS descriptor exposure, successful NTB traffic through the shared netdev, correct max-segment-size behavior, and clean repeated bind/unbind.
