# Research: sources/linux/drivers/usb/gadget/function/f_loopback.c

## Purpose

`f_loopback.c` implements a simple USB gadget loopback function used for peripheral and controller testing. It exposes one bulk OUT endpoint and one bulk IN endpoint. Data received from the host on OUT requests is queued back to the host on the IN endpoint using the same buffer, allowing host-side tests to verify transfer correctness, request queueing, endpoint enable/disable behavior, and throughput characteristics.

The driver is intentionally small and test-oriented. It has no userspace character device; configuration is handled through USB function instance options exposed by configfs.

## Important APIs and Data Structures

- `struct f_loopback` embeds `struct usb_function` and stores the IN endpoint, OUT endpoint, request queue length, and bulk buffer length.
- `loopback_intf` is the vendor-specific interface descriptor with two endpoints.
- `fs_loop_source_desc` and `fs_loop_sink_desc` describe full-speed bulk IN and OUT endpoints.
- `hs_loop_source_desc` and `hs_loop_sink_desc` provide high-speed bulk descriptors with 512-byte max packet size.
- `ss_loop_source_desc`, `ss_loop_sink_desc`, and their companion descriptors provide super-speed bulk descriptors with 1024-byte max packet size.
- `loopback_complete()` is the central request-completion state machine that flips completed requests between OUT receive and IN transmit directions.
- `alloc_requests()` allocates paired IN and OUT requests, shares each OUT buffer with its corresponding IN request, and initially queues all OUT requests.
- Configfs options are represented by `struct f_lb_opts` from `g_zero.h`, especially `qlen` and `bulk_buflen`.

## Control Flow

Instance allocation starts in `loopback_alloc_instance()`, which allocates `struct f_lb_opts`, initializes its lock, sets defaults from `GZERO_BULK_BUFLEN` and `GZERO_QLEN`, installs the free callback, and registers configfs attributes for `qlen` and `bulk_buflen`.

`loopback_alloc()` creates a `struct f_loopback`, increments the option refcount under lock, copies queue length and buffer length from options, defaults zero `qlen` to 32, and installs USB function callbacks for bind, set_alt, disable, strings, and free.

`loopback_bind()` allocates a composite interface ID and string ID, autoconfigures full-speed IN and OUT bulk endpoints, mirrors the selected endpoint addresses into high-speed and super-speed descriptors, and assigns descriptor arrays for all supported speeds. If either endpoint cannot be autoconfigured, it returns `-ENODEV`.

`loopback_set_alt()` disables any prior endpoint state and then calls `enable_loopback()`. That helper configures and enables the IN endpoint, configures and enables the OUT endpoint, then calls `alloc_requests()` to allocate and queue the initial OUT request pool.

`alloc_requests()` creates `qlen` request pairs. The OUT request owns the allocated buffer, while the IN request points at the same buffer. Each request stores its counterpart in `context`, both use `loopback_complete()`, and only the OUT request is queued initially.

`loopback_complete()` alternates requests. When an OUT request completes successfully, the function takes its paired IN request, sets `in_req->zero` based on whether the OUT transfer was shorter than the buffer length, sets the IN length to `req->actual`, and queues it on the IN endpoint. When an IN request completes successfully, it retrieves the paired OUT request from `context` and queues that OUT request again to receive more data. Error completions free both sides of the pair.

`loopback_disable()` calls `disable_loopback()`, which disables both endpoints through `disable_endpoints()`. `lb_free_func()` drops the option refcount, frees assigned descriptors, and releases the `struct f_loopback`.

## Dependencies

This driver depends on the USB composite gadget framework for `struct usb_function`, interface ID allocation, string ID allocation, descriptor assignment, endpoint autoconfiguration, endpoint speed configuration, endpoint enable/disable, request allocation, and request queuing.

It also depends on common gadget-zero helpers from `g_zero.h` and function utilities from `linux/usb/func_utils.h`. Helpers such as `alloc_ep_req()`, `free_ep_req()`, and `disable_endpoints()` are used rather than implemented locally. Configfs integration uses `struct f_lb_opts`, config items, configfs attributes, and option locking/refcounting.

## Integration Points

- The function registers itself with `DECLARE_USB_FUNCTION(Loopback, loopback_alloc_instance, loopback_alloc)`.
- Module entry/exit helpers `lb_modinit()` and `lb_modexit()` register and unregister `Loopbackusb_func`.
- Configfs exposes `qlen` and `bulk_buflen`; both are mutable only while no live function references the instance.
- The USB composite core calls bind, set_alt, disable, and free callbacks.
- Host-side USB test software interacts only through the bulk OUT and bulk IN endpoints.

## Risks

Request ownership is implicit. The driver does not maintain an explicit list of submitted requests; it relies on endpoint disable and completion status to clean up. The completion handler frees the paired request by choosing the opposite endpoint based on the current completion endpoint, so changes to request pairing or contexts can easily introduce leaks or double frees.

The IN request reuses the OUT request's buffer. This is efficient but means the OUT request must not be requeued until the paired IN transfer completes. The current state machine enforces that by alternating on completion; any parallelization must preserve that invariant.

`loopback_set_alt()` unconditionally disables before enabling and assumes alternate setting zero. Unexpected alternate-setting use or partial enable failure must continue to release enabled endpoints correctly.

Global descriptor templates are patched with interface IDs, string IDs, and endpoint addresses at bind time. Multiple instances depend on descriptor assignment and composite behavior handling those static templates safely.

Queue length and buffer length are user-configurable through configfs. Very large values may increase memory pressure because `alloc_requests()` allocates one OUT buffer and one IN request per queue slot.

## Test and Build Signals

Build signals include compiling gadget-zero support, USB composite support, configfs function support, and this loopback function registration path.

Functional tests should bind the loopback function in a composite gadget, enumerate at full, high, and super speed where hardware allows, and verify that bulk data written by the host to OUT is read back unchanged from IN. Tests should vary transfer sizes below, equal to, and above `bulk_buflen`, include short packets, and exercise multiple queued transfers up to `qlen`.

Configuration tests should set `qlen` and `bulk_buflen` before binding, verify writes are rejected with `-EBUSY` after allocation/reference, and confirm zero `qlen` falls back to 32 in `loopback_alloc()`. Lifecycle tests should repeatedly set alternate configuration, disable, disconnect, and unbind while transfers are active to catch request cleanup regressions.
