# Research: sources/linux/drivers/clk/imx/clk-imx8qxp-lpcg.h

**Purpose**
- Provides register-offset constants for LPCG blocks inside the LSIO, Connectivity, and ADMA subsystems on i.MX8QXP.
- Serves as the address map used by the hard-coded legacy LPCG registration path in `clk-imx8qxp-lpcg.c`.

**Important APIs/Data Structures**
- The file contains only `#define` constants such as `LSIO_PWM_0_LPCG`, `CONN_USDHC_0_LPCG`, and `ADMA_LPUART_0_LPCG`.
- The constants encode block-relative offsets, not full physical addresses.

**Control Flow**
- There is no executable logic here.
- The values are consumed when constructing `base + offset` register pointers for LPCG gates.

**Dependencies**
- Included by `clk-imx8qxp-lpcg.c`.
- Its naming scheme implicitly depends on the subsystem partitioning used by the i.MX8QXP clock and interconnect documentation.

**Integration Points**
- Acts as the shared map between subsystem-compatible strings and the actual LPCG register locations.
- Lets the registration code remain data-driven instead of scattering literal offsets throughout probe code.

**Risks**
- A single wrong offset misroutes every clock defined against that constant and can manifest as probe failures in unrelated peripheral drivers.
- The header has no type safety or compile-time validation beyond simple macro expansion.

**Test/Build Signals**
- Build-time coverage is only indirect through users such as `clk-imx8qxp-lpcg.c`.
- Runtime confirmation comes from successful registration and operation of the clocks that point at these offsets.
