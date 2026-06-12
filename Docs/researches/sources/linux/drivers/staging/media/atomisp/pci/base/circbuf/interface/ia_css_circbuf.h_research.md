# Research: sources/linux/drivers/staging/media/atomisp/pci/base/circbuf/interface/ia_css_circbuf.h

## Purpose
Defines the public CSS circular-buffer interface used by host/SP-facing AtomISP code.

## Important APIs/Data Structures
`ia_css_circbuf_t` pairs a descriptor with an element array. APIs include create/destroy, push/pop, extract, peek, peek-from-start, size/free/used queries, element helpers, and `ia_css_circbuf_increase_size()`.

## Control Flow
Inline operations update `desc->start` and `desc->end` using modular arithmetic. Push builds an element, writes it at `end`, and advances `end`; pop is implemented in the C file and advances `start`.

## Dependencies
Depends on `sp.h`, `type_support.h`, `math_support.h`, `assert_support.h`, `platform_support.h`, `ia_css_circbuf_comm.h`, and `ia_css_circbuf_desc.h`.

## Integration Points
Used by CSS queues/tagger-style buffering where lockless producer/consumer state is shared through a compact descriptor.

## Risks
Callers must check full/empty before push/pop. Capacity is effectively reduced by one padding slot. `increase_size()` assumes backing storage already has room.

## Test/Build Signals
Build validates descriptor/element types. Unit-style signals should cover wraparound, full/empty boundaries, negative offsets, extraction shifting, and size growth.
