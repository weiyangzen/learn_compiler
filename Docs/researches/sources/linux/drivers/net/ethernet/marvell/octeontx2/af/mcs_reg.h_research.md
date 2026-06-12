# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/mcs_reg.h

## Purpose

`mcs_reg.h` is the register map for the Marvell MCS driver. It defines MMIO offsets for top-level MCS, MIL/HIL/link, PAB, PEX, BBE, CPM RX/TX, CSE statistics, and interrupt registers, with many macros selecting different offsets for CN10K-B versus CNF10K-B based on `mcs->hw->mcs_blks`.

## Important APIs and Data Structures

- The file defines macros rather than functions or data structures.
- Top-level/MIL macros include `MCSX_IP_MODE`, `MCSX_MIL_GLOBAL`, `MCSX_LINK_LMACX_CFG()`, `MCSX_MIL_RX_GBL_STATUS`, and `MCSX_MIL_IP_GBL_STATUS`.
- PEX/PAB macros cover port config, custom VLAN/tag config, control-packet rule tables, rule enable registers, PTP/custom header config, and FIFO skid config.
- CPM macros cover flow TCAM data/mask/enable, SecY maps and policies, SC CAM, SA maps/policies/PN tables, PN thresholds, auto-rekey, and active SA state.
- CSE macros cover RX/TX SecY, SC, SA, flow ID, port, parser, and packet/octet counters plus clear/control registers.
- Interrupt macros cover IP interrupt control, top summary, CPM RX/TX interrupt registers, BBE interrupt registers, and PAB interrupt registers.

## Control Flow

- There is no runtime control flow in the header, but many macros are GNU C statement expressions that compute offsets at call sites.
- Offset selection follows the pattern: start with the CN10K-B address, switch to the CNF10K-B address when `mcs->hw->mcs_blks > 1`, then add index strides.
- Driver functions pass these macros to `mcs_reg_read()` and `mcs_reg_write()`, so register calculation happens inline in the caller's expression.

## Dependencies

- Includes `<linux/bits.h>` for bit macros used by companion files.
- Assumes every statement-expression macro is expanded in a scope containing a variable named `mcs` that points to `struct mcs`.
- Depends on hardware capability setup in `mcs.c` or `mcs_cnf10kb.c` to set `mcs->hw->mcs_blks` before any variant-sensitive register macro is used.

## Integration Points

- `mcs.c` uses this header throughout probe, stats, resource management, register programming, parser setup, and interrupt handling.
- `mcs_cnf10kb.c` uses CNF10K-B register forms for parser config, mapping, force-clock handling, and interrupt decoding.
- `mcs_rvu_if.c` directly uses selected registers for PTP/custom header handling and otherwise routes through `mcs.c` APIs.
- The register map is the binding layer between mailbox-visible MACsec operations and actual hardware tables.

## Risks

- The statement-expression macros have hidden dependency on a local `mcs` identifier; using them in a scope with a differently named pointer will fail to compile or accidentally use another symbol.
- Some second-bank enable macros are fixed constants for CN10K-B and do not have an obvious CNF10K-B alternate, so callers must know which hardware has more than 64 entries.
- Several macros expose raw offsets without range checks for indexes, so caller-side validation is required.
- Large macro-only register maps are hard to unit test and easy to regress when hardware revisions add new offsets.
- `MCSX_PAB_TX_SLAVE_PAB_INT_INTR_RW` uses the CN10K-B base `0x16f8ull`, which visually matches the RX interrupt clear register rather than the nearby TX block; this warrants datasheet confirmation.

## Test and Build Signals

- Build signals include successful compilation of all call sites with a visible `mcs` variable and no type/statement-expression warnings.
- Register tests should compare computed offsets for representative CN10K-B and CNF10K-B `mcs_blks` values across PEX, CPM, CSE, BBE, PAB, and interrupt blocks.
- Runtime signals include successful probe-time global configuration, correct parser defaults, working stats reads, and interrupts clearing without repeated stuck status bits.
