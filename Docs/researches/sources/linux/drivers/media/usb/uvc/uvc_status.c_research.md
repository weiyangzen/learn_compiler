# Research: sources/linux/drivers/media/usb/uvc/uvc_status.c

## Purpose

This file implements the USB Video Class status interrupt endpoint for `uvcvideo`. It receives asynchronous control and streaming status notifications, optionally exposes camera-button events through the input subsystem, and reference-counts the status URB across open users and power-management transitions.

## Important APIs/Data Structures

- `uvc_status_init()`, `uvc_status_unregister()`, `uvc_status_cleanup()`, `uvc_status_resume()`, `uvc_status_suspend()`, `uvc_status_get()`, and `uvc_status_put()` are the exported status lifecycle entry points declared in `uvcvideo.h`.
- `struct uvc_device` fields used here include `int_ep`, `int_urb`, `status`, `status_lock`, `status_users`, `flush_status`, `input`, and `async_ctrl`.
- `struct uvc_status`, `struct uvc_status_control`, and `struct uvc_status_streaming` describe the packed interrupt payload parsed by the completion handler.
- `uvc_status_complete()` is the URB callback. It dispatches `UVC_STATUS_TYPE_CONTROL` to `uvc_event_control()` and `UVC_STATUS_TYPE_STREAMING` to `uvc_event_streaming()`.
- With `CONFIG_USB_VIDEO_CLASS_INPUT_EVDEV`, `uvc_input_init()`, `uvc_input_unregister()`, and `uvc_input_report_key()` allocate and report a `KEY_CAMERA` input device.

## Control Flow

- Initialization sets up `dev->status_lock`, allocates a status buffer and interrupt URB when `dev->int_ep` exists, corrects high-speed interval quirks under `UVC_QUIRK_STATUS_INTERVAL`, fills the URB, and initializes optional input reporting.
- `uvc_status_get()` starts the URB on the first user and increments `status_users`; `uvc_status_put()` stops it when the last user drops the status endpoint.
- A successful interrupt completion parses the status type. Streaming event zero is treated as a button event, while nonzero streaming events are logged as stream errors.
- Control events validate length, event type, and attribute, find the matching `struct uvc_control` by walking chains and entities, and hand value-change events to `uvc_ctrl_status_event_async()`.
- If the control path queues asynchronous work, the URB is not immediately resubmitted by the completion handler. Otherwise the handler resets the interval and resubmits in atomic context.
- Stop/suspend sets `flush_status` with release ordering, cancels pending async control work, processes any cancelled event synchronously with `uvc_ctrl_status_event()`, kills the URB, cancels again to cover completion-race work, and then clears `flush_status`.

## Dependencies

- USB core APIs: `usb_alloc_urb`, `usb_fill_int_urb`, `usb_submit_urb`, `usb_kill_urb`, `usb_rcvintpipe`, endpoint descriptors, and USB speed information.
- UVC control helpers from the same driver: `uvc_ctrl_status_event_async()` and `uvc_ctrl_status_event()`.
- UVC topology structures from `uvcvideo.h`: device chains, entities, controls, status packets, and quirk flags.
- Optional Linux input subsystem support guarded by `CONFIG_USB_VIDEO_CLASS_INPUT_EVDEV`.
- Kernel concurrency primitives: `mutex`, `guard(mutex)`, `cancel_work_sync()`, and `smp_store_release()`.

## Integration Points

- `uvc_pm_get()` in the V4L2 API path calls `uvc_status_get()` so status events are active around control-sensitive ioctls.
- Driver suspend/resume calls `uvc_status_suspend()` and `uvc_status_resume()` to pause and restart the interrupt endpoint without losing the user count.
- Control-status events integrate with the control cache/event code in the UVC control subsystem, allowing hardware-originated control changes to become V4L2 control events.
- Camera-button events integrate with userspace input consumers through `KEY_CAMERA` when the streaming header advertises host-handled trigger support.

## Risks

- URB resubmission races are subtle. `flush_status`, barriers, `usb_kill_urb()`, and double `cancel_work_sync()` are all part of the guarantee that async work cannot requeue the status URB across stop/start boundaries.
- The status buffer is shared with the interrupt URB callback. Any change to allocation, teardown, or callback lifetime must preserve URB ownership ordering.
- Control event routing depends on entity IDs and selectors matching parsed descriptors. Incorrect descriptor parsing elsewhere can make valid events appear unhandled.
- Input device registration is optional; callers must not assume `dev->input` exists even when streaming status events arrive.
- Unsupported status attributes are currently logged and ignored. Adding handling for info/min/max/failure notifications must avoid blocking in URB completion context.

## Test/Build Signals

- Build signal: this file requires the UVC internal declarations in `uvcvideo.h` and optional input stubs must compile both with and without `CONFIG_USB_VIDEO_CLASS_INPUT_EVDEV`.
- Runtime signal: `UVC_DBG_STATUS` messages show status type, control selector, control attribute, and button state parsing.
- PM signal: repeated open/close and suspend/resume cycles should not report failed status URB resubmits or leave `status_users` imbalanced.
- Behavioral signal: devices with trigger support should emit `KEY_CAMERA`; devices with UVC control status interrupts should still resubmit the URB after async control handling.
