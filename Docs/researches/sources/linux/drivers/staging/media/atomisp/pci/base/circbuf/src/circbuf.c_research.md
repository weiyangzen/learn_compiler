# Research: sources/linux/drivers/staging/media/atomisp/pci/base/circbuf/src/circbuf.c

## Purpose
Provides non-inline implementation for CSS circular-buffer creation, destruction, pop, extraction, peeking, and dynamic size growth.

## Important APIs/Data Structures
Implements `ia_css_circbuf_create()`, `destroy()`, `pop()`, `extract()`, `peek()`, `peek_from_start()`, and `increase_size()`. Internal helpers read the oldest element, shift chunks after extraction, and get element values.

## Control Flow
Create initializes descriptor indices and clears all elements. Pop reads `start`, clears it, and advances `start`. Extract handles offset zero via pop, returns zero for out-of-range offsets, or removes an interior element by shifting older elements. Size growth adjusts `size`, optionally appends elements, and repairs wrapped `end/start`.

## Dependencies
Depends on `ia_css_circbuf.h` and `assert_support.h`.

## Integration Points
Backs the public circular-buffer API used by CSS queue/tagger logic.

## Risks
Most boundary enforcement is via assertions; production builds may not protect against invalid offsets or empty/full misuse. Size growth relies on preallocated backing storage and `u8` arithmetic.

## Test/Build Signals
Build catches interface drift. Tests should exercise create/pop/extract/peek, wrapped buffers, out-of-range extraction, and `increase_size()` with wrapped `end`.
