# Research: sources/linux/net/hsr/hsr_device.h

## Purpose
Declares the HSR/PRP virtual device API shared with netlink, notifier, and other HSR modules.

## Important APIs/Data Structures
- `hsr_del_ports()` tears down all ports in an HSR instance.
- `hsr_dev_setup()` initializes net_device defaults before registration.
- `hsr_dev_finalize()` completes device creation with slave/interlink devices and protocol configuration.
- `hsr_check_carrier_and_operstate()` recomputes master carrier and operstate.
- `hsr_get_max_mtu()` computes master MTU limit from slaves.

## Control Flow
This header has no runtime control flow. It defines the callable surface implemented by `hsr_device.c`.

## Dependencies
- Includes `<linux/netdevice.h>` and `hsr_main.h`.
- Uses `struct hsr_priv`, `struct net_device`, and `struct netlink_ext_ack`.

## Integration Points
- Included by `hsr_main.c` for notifier-driven state updates.
- Included by creation/control code outside this work item to set up and finalize devices.

## Risks
- `hsr_dev_finalize()` has many ownership side effects; callers must follow its expected pre-registration setup and error handling.
- API exposes raw `struct net_device *slave[2]`, making caller validation important.

## Test/Build Signals
- Compile-time signal is prototype consistency with `hsr_device.c`.
- No standalone tests exist for the header.
