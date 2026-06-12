# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper-errata.h

## Purpose
Provides a narrow helper-layer hook for Octeon hardware errata handling. In this header, the scope is a single QLM-related workaround.

## Important APIs/Data Structures
- `__cvmx_helper_errata_qlm_disable_2nd_order_cdr(int qlm)` is the only exported symbol and expresses a board or bring-up phase action against one QLM lane group.

## Control Flow
The header itself contains no flow, but the intended pattern is simple: link or SerDes bring-up code detects that a specific model or revision needs the workaround and invokes this helper before or during QLM configuration. The function is side-effectful and likely writes directly to SerDes tuning registers.

## Dependencies
- Implicitly depends on chip-model or pass-level detection performed by the caller or the implementation.
- Depends on stable QLM numbering across the helper stack.
- Has no direct include dependencies in the header, emphasizing that it is a leaf declaration rather than a policy layer.

## Integration Points
- Used by higher-level helper code that brings up SGMII, XAUI, or other QLM-backed interfaces.
- Acts as the explicit boundary between generic helper sequencing and model-specific errata handling.

## Risks
- A function this narrow is easy to ignore during refactors, but missing an erratum workaround often causes intermittent analog link failures rather than clean hard failures.
- Applying the workaround on the wrong QLM or wrong chip pass could degrade link quality instead of improving it.

## Test/Build Signals
- Compile-time coverage is limited to prototype consumers.
- Runtime signals would be link-training stability and QLM reliability on affected silicon revisions; regressions here would usually appear only on specific boards or passes.
