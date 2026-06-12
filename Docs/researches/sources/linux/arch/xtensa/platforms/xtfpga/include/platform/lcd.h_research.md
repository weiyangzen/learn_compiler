# Research: sources/linux/arch/xtensa/platforms/xtfpga/include/platform/lcd.h

**Purpose**
Declares XtFPGA LCD helper functions when LCD support is enabled and provides no-op inline stubs otherwise.

**Important APIs/Data Structures**
- `lcd_disp_at_pos()`, `lcd_shiftleft()`, and `lcd_shiftright()` or their stubbed inline versions.

**Control Flow**
Header-only compile-time dispatch between real declarations and empty inline functions.

**Dependencies**
- `CONFIG_XTFPGA_LCD`.

**Integration Points**
- Lets board setup code call LCD helpers unconditionally without carrying `#ifdef`s through every caller.

**Risks**
- Stubs make missing LCD support silent; platform code may appear to “work” while dropping user-visible status output.

**Test/Build Signals**
- Build signal: declaration-vs-stub behavior depends on config.
- No runtime diagnostics from the header itself.
