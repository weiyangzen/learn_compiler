# Research: sources/linux/arch/xtensa/platforms/xtfpga/Makefile

**Purpose**
Builds the xtfpga platform setup code and optional LCD support object.

**Important APIs/Data Structures**
- Always includes `setup.o`; conditionally adds `lcd.o` under `CONFIG_XTFPGA_LCD`.

**Control Flow**
Pure Kbuild declaration.

**Dependencies**
- XtFPGA platform and LCD config symbols.

**Integration Points**
- Selects whether board setup can call into a real LCD implementation or only the inline stubs from the header.

**Risks**
- Missing `lcd.o` is fine only because the header provides stubs; if callers expect visible LCD output, config drift can be confusing.

**Test/Build Signals**
- Build signal: object inclusion only.
- No runtime signal from the Makefile itself.
