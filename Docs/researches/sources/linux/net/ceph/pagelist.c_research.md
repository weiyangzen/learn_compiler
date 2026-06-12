# Research: sources/linux/net/ceph/pagelist.c

## Purpose

`pagelist.c` implements `struct ceph_pagelist`, a small reference-counted append-only byte buffer backed by a linked list of pages. It is used to build Ceph message payload fragments such as class call names, xattr data, notify acknowledgements, and other encoded request data without requiring one contiguous allocation.

## Important APIs and Data Structures

- `struct ceph_pagelist` contains a page list head, a reserve free-list, the currently mapped tail pointer, total `length`, remaining `room` in the tail page, `num_pages_free`, and a refcount.
- `ceph_pagelist_alloc()` creates an empty pagelist with one reference.
- `ceph_pagelist_release()` drops a reference and, on last put, unmaps the tail, frees active pages, frees reserved pages, and frees the pagelist.
- `ceph_pagelist_append()` appends arbitrary bytes to the mapped tail, adding pages as needed.
- `ceph_pagelist_reserve()` preallocates enough free-list pages so future appends of a given size can avoid allocation.
- `ceph_pagelist_free_reserve()` frees pages held only for future appends.

## Control Flow

Allocation initializes empty active and reserve lists, clears tail mapping, and sets the refcount. Appending copies into the current mapped tail while enough room exists. If the requested append exceeds the remaining room, it copies the available tail bytes, updates length and room, allocates or consumes a reserve page through `ceph_pagelist_addpage()`, maps it with `kmap()`, and continues. Adding a page first unmaps any previous tail with `kunmap()` so only the latest tail remains mapped.

Reserve handling converts missing byte space into a number of pages and fills `free_list` with page-cache pages. Release and free-reserve walk their lists, unlink each page, free it, and maintain `num_pages_free`.

## Dependencies

The file depends on kernel page allocation/freeing, highmem mapping (`kmap()`/`kunmap()`), list APIs, refcount APIs, slab allocation, `PAGE_SIZE`/`PAGE_SHIFT`, and Ceph pagelist declarations.

## Integration Points

`osd_client.c` uses pagelists to encode OSD class request info/data, xattr name/value payloads, notify request bodies, and notify acknowledgements. Messenger code can send a pagelist as a message data item through `ceph_msg_data_add_pagelist()`. Ceph encode helper macros in headers commonly append scalar values into these pagelists.

## Risks

`ceph_pagelist_append()` assumes `mapped_tail` is valid when copying; callers normally reserve or trigger page creation before appending to an empty pagelist through append paths that need to be checked carefully. Pointer arithmetic on `void *buf` relies on compiler extensions. The pagelist is not internally synchronized, so callers must serialize appends and releases. Reserve pages are separate from active pages and must be released on error paths to avoid leaks. Tail mapping must be paired correctly with the last active page.

## Test and Build Signals

Build requires highmem and page-cache allocation APIs. Useful test signals include appending across page boundaries, appending after reserve, reserve with already sufficient room, allocation failure during append/reserve, last-reference release freeing active and reserved pages, and message-send paths consuming pagelist length correctly.
