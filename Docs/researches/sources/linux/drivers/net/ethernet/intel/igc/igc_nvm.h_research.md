# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_nvm.h

## Purpose
`igc_nvm.h` is the public declaration header for the IGC NVM helper routines implemented in `igc_nvm.c`. It gives other IGC driver units access to MAC-address reading, EERD word reads, checksum validation, and checksum update without exposing the local polling helper or implementation details.

## Important APIs/data structures
- `igc_read_mac_addr(struct igc_hw *hw)` declares the routine that fills `hw->mac.perm_addr` and `hw->mac.addr`.
- `igc_read_nvm_eerd(struct igc_hw *hw, u16 offset, u16 words, u16 *data)` declares the range-checked EERD read path.
- `igc_validate_nvm_checksum(struct igc_hw *hw)` declares checksum verification against the NVM sum convention.
- `igc_update_nvm_checksum(struct igc_hw *hw)` declares checksum recomputation and writeback.
- The header assumes `s32`, `u16`, and `struct igc_hw` are already visible to includers through surrounding IGC headers; it does not include those definitions directly.

## Control flow
There is no executable control flow in this header. Its include guard `_IGC_NVM_H_` prevents duplicate declarations, and its prototypes define the callable NVM surface used by operation tables and other driver modules.

## Dependencies
The header depends on the IGC build context to provide fixed-width kernel aliases and the `struct igc_hw` declaration before or through inclusion. It intentionally does not include `igc_hw.h` or `igc_mac.h`, keeping the header small but making include order important for standalone use.

## Integration points
- Device invariant setup can wire these functions into `hw->nvm.ops`.
- MAC/probe code can call the declared routines directly or indirectly through operation tables.
- `igc_nvm.c` includes this header to keep definitions and declarations synchronized.
- Any ethtool, diagnostic, or maintenance code that needs NVM checksum or read support should include this header rather than redeclaring functions.

## Risks
- Because the header does not include the type definitions it uses, moving it into a new include context can create compile failures unless `s32`, `u16`, and `struct igc_hw` are already declared.
- Prototype drift between this header and `igc_nvm.c` would break builds or operation-table assignments; the compact header makes that easy to audit.
- The header exposes checksum update as a public IGC helper even though write support depends on the active NVM ops table; callers must still handle unsupported or failing writes.

## Test/build signals
- A kernel build should catch missing type visibility, mismatched prototypes, or stale declarations through compiler errors in includers.
- Link-time signals should confirm all four declared functions are defined exactly once by `igc_nvm.c`.
- Functional signals come from callers: successful probe-time NVM validation and MAC address population, plus any checksum update path returning delegated write errors accurately.
