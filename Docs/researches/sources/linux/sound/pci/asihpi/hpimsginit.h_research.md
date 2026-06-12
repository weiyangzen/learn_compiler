# Research: sources/linux/sound/pci/asihpi/hpimsginit.h

## Purpose

`hpimsginit.h` declares the shared initialization API for AudioScience HPI message and response buffers. It is a small contract header that lets request builders and lower-level handlers create correctly shaped HPI headers without duplicating object-size logic.

## Important APIs and Data Structures

The header declares `hpi_init_response()`, `hpi_init_message_response()`, `hpi_init_responseV1()`, and `hpi_init_message_responseV1()`. The declarations operate on `struct hpi_message`, `struct hpi_response`, `struct hpi_message_header`, and `struct hpi_response_header`, all supplied by `hpi_internal.h` before inclusion.

## Control Flow

There is no executable control flow in this header. Its comments establish the intended use: a response may be initialized on its own when a lower layer is answering a message, but any outgoing message should be paired with a prepared response buffer.

## Dependencies

The header depends on HPI core structure and `u16` type definitions being visible to includers. It is included by `hpifunc.c`, `hpimsginit.c`, `hpimsgx.c`, and `hpioctl.c`.

## Integration Points

This header is the compile-time link between request-producing code and `hpimsginit.c`. It also bridges current HPI messages and legacy V1 header paths used by older API wrappers in `hpifunc.c`.

## Risks

Prototype drift here would affect most ASI HPI call sites. Because the header does not include `hpi_internal.h` itself, it relies on include ordering from consumers. The V1 functions expose raw buffer sizes, so callers must pass sizes that match their concrete legacy message/response layouts.

## Test and Build Signals

The main build signal is clean compilation of ASI HPI files with no implicit declarations or type mismatches. Runtime signals are indirect: initialized responses should have nonzero size/type fields, and callers should not observe stale header data after using these helpers.
