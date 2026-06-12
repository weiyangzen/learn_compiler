# Research: sources/linux/net/x25/x25_link.c

## Purpose

`x25_link.c` manages X.25 neighbours, link restart state, queued transmit while links are establishing, device up/down lifecycle, subscription ioctls, and T20 restart timer behavior.

## Important APIs/Data Structures

- `x25_neigh_list` and `x25_neigh_list_lock` track neighbours.
- `x25_link_control()` handles restart, restart confirmation, and diagnostic frames on LCI 0.
- `x25_transmit_link()` queues or sends packets based on link state.
- `x25_link_device_up()`/`x25_link_device_down()` add and remove neighbours for devices.
- `x25_get_neigh()` returns referenced neighbours.
- `x25_subscr_ioctl()` gets/sets extended mode and global facility masks.

## Control Flow

When a device comes up, a neighbour is allocated with default standard mode, facility mask, queue, T20 timer, and refcount. First transmit on a down link queues the skb and sends an interface connect. Link establishment sends restart request and starts T20. Restart confirmation moves to ready state and drains queued packets. Restart requests can clear existing virtual calls and reply with confirmation. Link termination purges queued packets, stops T20, and kills sockets bound to the neighbour.

## Dependencies

The file depends on timers, netdevice lifetimes, neighbour refcounts, `x25_establish_link()`, `x25_send_frame()`, `x25_kill_by_neigh()`, route/device helpers, and user-copy helpers for subscription ioctls.

## Integration Points

`af_x25.c` netdevice notifier calls link up/down/terminated helpers. `x25_dev.c` sends LCI-zero control frames here. `x25_out.c`, `x25_subr.c`, and forwarding use `x25_transmit_link()` for packet output.

## Risks

Neighbour list removal and device references must stay balanced. Queued packets can accumulate while the link is not ready. T20 restart retries continue until confirmation or termination. Subscription changes alter extended sequence mode and facility negotiation for future calls.

## Test/Build Signals

Signals include neighbour creation on `ARPHRD_X25` registration, restart request/confirmation exchange, T20 retry behavior, queue draining after link ready, subscription ioctl get/set behavior, and socket cleanup on link termination.
