# Research: sources/linux/drivers/greybus/manifest.c

## Purpose

This file parses Greybus interface manifests. It validates descriptor framing, extracts strings and interface features, creates bundle devices, attaches CPort descriptors to bundles, and rejects malformed manifests before child devices are registered.

## Important APIs/Data Structures

- `struct manifest_desc` is an internal list node pointing at one descriptor's data inside the manifest buffer.
- `gb_manifest_parse()` is the public parser entry point.
- `identify_descriptor()` validates descriptor size, type, and minimum expected layout.
- `gb_string_get()` resolves string descriptor IDs and duplicates them as NUL-terminated strings.
- `gb_manifest_parse_bundles()` creates `struct gb_bundle` children.
- `gb_manifest_parse_cports()` copies CPort descriptors into each bundle.

## Control Flow

Parsing starts by checking that the manifest descriptor list is empty, validating the manifest header size, exact size match, and supported major version. The first pass walks every descriptor, calls `identify_descriptor()`, and stores validated descriptors on `intf->manifest_descs`.

The second phase requires exactly one interface descriptor. `gb_manifest_parse_interface()` resolves vendor and product strings into the control device, copies interface feature flags, releases the interface descriptor, and parses bundles. Bundle parsing repeatedly consumes bundle descriptors, skips legacy control bundles, rejects control-class bundles, creates bundle objects, and parses their CPorts. CPort parsing rejects invalid, control, and duplicate CPort IDs for a bundle, then copies descriptors into `bundle->cport_desc`.

At exit, all remaining descriptor nodes are released. Successful parses may still log excess descriptors for forward compatibility.

## Dependencies

The parser depends on Greybus manifest and descriptor structs from `<linux/greybus.h>`, endian helpers, list APIs, allocation helpers, and bundle creation/destruction helpers. It does not own the original manifest buffer; descriptor nodes point into the caller-provided buffer while parsing.

## Integration Points

`interface.c` calls `gb_manifest_parse()` after retrieving manifest data over the control connection. Created bundles are later registered by `gb_interface_enable()`, and protocol drivers bind through the Greybus bus. Vendor/product strings are stored on the interface control object.

## Risks

Descriptor nodes store pointers into the manifest buffer, so parsing must finish before the caller frees that buffer. The parser is strict about one interface descriptor and at least one valid non-control bundle, but tolerant of individual bundle CPort failures; this can produce a partially populated interface. String descriptors are removed when consumed, so duplicate references to the same string ID would fail after first use. Excess descriptors are only informational, which helps forward compatibility but can hide unused manifest content.

## Test/Build Signals

Build signals include descriptor struct layout compatibility with Greybus UAPI definitions and bundle helper linkage. Runtime signals include successful interface enable after manifest fetch, expected bundle count, copied CPort descriptors, vendor/product strings in control state, and error logs for malformed sizes, invalid descriptor types, duplicate CPorts, missing interface descriptor, or control-class bundles.
