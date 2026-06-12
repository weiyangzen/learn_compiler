# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front_evtchnl.c

## Purpose
Creates, publishes, services, and frees Xen event channels and shared rings for the display frontend. It handles both request/response channels and backend-to-frontend event channels.

## Important APIs/Data Structures
The public APIs are create, publish, flush, set-state, and free-all functions for event-channel pairs. Request channels hold `xen_displif_front_ring`, completion, response status, and a request mutex. Event channels hold `xendispl_event_page`.

## Control Flow
Creation allocates one request and one event channel per connector, sets up Xen shared pages, grants, event-channel ports, and IRQ handlers. Publishing writes grant refs and ports to XenStore in a transaction. Request IRQs scan responses and complete matching operations; event IRQs consume frame-done events and call KMS frame completion.

## Dependencies
The implementation depends on Xenbus ring setup/teardown, event-channel IRQ binding, grant references, Xen display protocol structs, Linux completions, and the frontend IO spinlock.

## Integration Points
The core frontend uses these functions during Xenbus `InitWait`, request submission, backend connection, and teardown. KMS receives page-flip completion through `xen_drm_front_on_frame_done()`.

## Risks
Request matching uses a single current event id per channel, so serialization by `req_io_lock` is required. Event ids that do not match are skipped. Cleanup must complete waiters with `-EIO` to avoid stranded DRM operations.

## Test/Build Signals
Build requires Xen event, grant, and ring headers. Runtime signals include XenStore publication success, IRQ delivery, request completions, and frame-done event handling.
