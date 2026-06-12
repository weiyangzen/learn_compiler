# Research: sources/linux/drivers/usb/gadget/u_f.c

## Purpose

`u_f.c` provides a small shared helper for USB gadget functions: allocation of an endpoint request with an attached data buffer sized appropriately for the endpoint direction.

## Important APIs and Data Structures

The sole exported API is `alloc_ep_req(struct usb_ep *ep, size_t len)`. It returns a `struct usb_request` allocated from `usb_ep_alloc_request()` with `req->length` and `req->buf` initialized.

## Control Flow

The helper allocates a request with `GFP_ATOMIC`. For OUT endpoints it aligns the requested length with `usb_ep_align()` because controllers may require aligned receive buffers; for IN endpoints it uses the requested length directly. It then allocates the backing buffer with `kmalloc()`. If buffer allocation fails, it frees the request and returns `NULL`.

## Dependencies

It depends on USB chapter 9 direction helpers, `linux/usb/func_utils.h`, endpoint allocation/freeing APIs, `usb_ep_align()`, and `kmalloc()`.

## Integration Points

`EXPORT_SYMBOL_GPL(alloc_ep_req)` makes this helper available to GPL gadget function modules. It centralizes a common request allocation pattern used by functions that do not need custom request wrappers.

## Risks

The helper does not set completion callbacks, DMA fields, or zeroing flags. Callers own all cleanup through `kfree(req->buf)` and `usb_ep_free_request()` patterns expected by their function. It assumes `ep->desc` is valid because it checks endpoint direction through the descriptor.

## Test and Build Signals

Build signal is successful compilation of gadget function modules that reference `alloc_ep_req`. Runtime checks should allocate for both IN and OUT endpoints, confirm OUT lengths are endpoint-aligned, verify `NULL` on allocation failure, and ensure callers release both buffer and request.
