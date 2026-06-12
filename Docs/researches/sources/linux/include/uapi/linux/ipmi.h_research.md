# Research: sources/linux/include/uapi/linux/ipmi.h

## Purpose
`ipmi.h` defines the user-space ABI for the Linux IPMI character-device interface. It lets applications send commands, receive command responses, asynchronous events, and incoming commands across multiple IPMI physical interfaces.

## Important APIs/Data Structures
Address overlays include `ipmi_addr`, `ipmi_system_interface_addr`, `ipmi_ipmb_addr`, `ipmi_ipmb_direct_addr`, and `ipmi_lan_addr`. Message structures include `ipmi_msg`, `kernel_ipmi_msg`, `ipmi_req`, `ipmi_req_settime`, and `ipmi_recv`. Command registration uses `ipmi_cmdspec` and `ipmi_cmdspec_chans`. Interface configuration uses `ipmi_channel_lun_address_set` and `ipmi_timing_parms`. Ioctls include `IPMICTL_SEND_COMMAND`, receive variants, command register/unregister calls, event subscription, address/LUN get/set, timing get/set, and maintenance-mode controls.

## Control Flow
A user opens the IPMI character device, sends a request with address, message ID, and raw message, then polls/selects and receives a response whose `msgid` correlates with the request. Asynchronous BMC events can be delivered to subscribed users, and registered command handlers receive incoming commands for selected netfn/cmd/channel tuples.

## Dependencies
The header includes `<linux/ipmi_msgdefs.h>` for IPMI constants and `<linux/compiler.h>` for `__user` annotations.

## Integration Points
It integrates with BMC system interfaces, IPMB, LAN-bridged IPMI channels, OEM channels, multi-user management applications, event consumers, and platform maintenance workflows.

## Risks
Read/write are intentionally not the data path; callers must use ioctls and correctly allocate address and data buffers. Receive truncation behavior differs between `IPMICTL_RECEIVE_MSG` and `IPMICTL_RECEIVE_MSG_TRUNC`. Some address/LUN ioctls affect the whole interface, not only the caller. Timeout and asynchronous event behavior must be expected in normal operation.

## Test/Build Signals
Build checks should verify ioctl structure availability with `__user` pointers. Runtime tests should send a benign command, correlate `msgid`, poll for events, exercise event subscription, validate receive-buffer-too-small behavior, and confirm maintenance mode get/set where supported.
