# Research: sources/linux/drivers/video/fbdev/core/fb_notify.c

## Purpose
This file implements the fbdev blocking notifier chain. It lets fbdev clients subscribe to framebuffer lifecycle and state-change events emitted by the core.

## Important APIs and Data Structures
The exported APIs are `fb_register_client()`, `fb_unregister_client()`, and `fb_notifier_call_chain()`. The shared state is `fb_notifier_list`, a `BLOCKING_NOTIFIER_HEAD`.

## Control Flow
Clients register or unregister their `struct notifier_block` with the blocking notifier chain. Event producers call `fb_notifier_call_chain(val, v)`, which invokes registered callbacks sequentially in the blocking notifier context and returns the notifier-chain result.

## Dependencies
The file depends on Linux notifier APIs, fbdev event definitions from `linux/fb.h`, and export infrastructure.

## Integration Points
fbdev core and drivers can notify subscribers such as console, backlight, or platform-specific consumers about framebuffer registration, mode changes, blanking, and related events. This object is built when `CONFIG_FB_NOTIFY` is selected.

## Risks
Because the chain is blocking, callbacks may sleep but can also delay event producers. Misbehaving callbacks can alter notification results or introduce ordering dependencies. Callers must pass event payloads matching the event code.

## Test and Build Signals
Build coverage requires `CONFIG_FB_NOTIFY`. Runtime signals include successful client registration/unregistration, callbacks invoked for emitted fb events, and no callbacks after unregister.
