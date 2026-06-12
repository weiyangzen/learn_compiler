# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/testmode.h

## Purpose
`testmode.h` defines the netlink testmode attribute and command IDs used by MVM-specific test hooks. It is a small ABI-style header for test commands carried in `NL80211_ATTR_TESTDATA`.

## Important APIs/data structures
- `enum iwl_mvm_testmode_attrs` defines attributes for command selection, NoA duration, and beacon-filter state.
- `IWL_MVM_TM_ATTR_MAX` and `NUM_IWL_MVM_TM_ATTRS` provide bounds for netlink attribute validation.
- `enum iwl_mvm_testmode_commands` defines `IWL_MVM_TM_CMD_SET_NOA` and `IWL_MVM_TM_CMD_SET_BEACON_FILTER`.

## Control flow
- This header has no executable flow. Consumers parse netlink testdata, read `IWL_MVM_TM_ATTR_CMD`, and then interpret command-specific attributes such as NoA duration or beacon-filter state.
- The enum layout makes the command ID the dispatch key and the remaining attributes command parameters.

## Dependencies
- Depends on nl80211 testmode plumbing outside this file.
- The defined commands assume MVM code can configure GO NoA and beacon filtering.

## Integration points
- Included by MVM testmode implementation code that handles vendor/test commands from userspace.
- Provides constants shared between kernel-side parser code and any userspace test tooling that constructs the testmode netlink payload.

## Risks
- Enum values are ABI-like once userspace relies on them; reordering or reusing IDs would break tests.
- Attribute types are only documented in comments here, so parser-side policy must enforce `u32` shape and valid ranges.
- The header itself cannot validate that NoA is used only on GO VIFs or that beacon-filter state is boolean.

## Test/build signals
- Build failures would show up in testmode parser code that includes this header.
- Runtime validation belongs to netlink parser tests or manual testmode commands for NoA and beacon filtering.
