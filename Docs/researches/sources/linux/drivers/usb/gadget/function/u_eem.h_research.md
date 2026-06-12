# Research: sources/linux/drivers/usb/gadget/function/u_eem.h

## Purpose
This header defines option storage for the USB CDC Ethernet Emulation Model gadget function.

## Important APIs and Data Structures
`struct f_eem_opts` embeds a USB function instance, stores the EEM `net_device`, records whether that netdev was already bound by a legacy composite driver, counts binds, and provides a mutex/refcount pair for configfs and symlink lifetime coordination.

## Control Flow
The EEM function allocates and initializes this state during instance creation. Later configfs operations read or update options under `lock`; bind/unbind paths use `bound` and `bind_count` to coordinate netdev registration and sharing.

## Dependencies
The header includes USB composite definitions. Its `net_device` member is managed by the Ethernet gadget utility layer and by the EEM function implementation.

## Integration Points
`f_eem.c` uses this struct together with `u_ether.c`'s generic network link support. The option object bridges configfs instance state, legacy composite ownership, and the data path exposed through the shared netdev.

## Risks
As with other Ethernet functions, refcount and bind counters must prevent attribute mutation while active and avoid double netdev registration. EEM framing is handled outside this header, so option state must be paired with correct wrap/unwrap behavior in the implementation.

## Test and Build Signals
Build signal is successful compilation of the EEM function. Runtime checks include creating an EEM configfs function, binding it into one or more configurations, seeing one netdev registration, and confirming unbind/free paths release the function instance safely.
