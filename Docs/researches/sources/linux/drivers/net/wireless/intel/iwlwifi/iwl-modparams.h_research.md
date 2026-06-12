# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-modparams.h

## Purpose
`iwl-modparams.h` defines the global iwlwifi module-parameter state and helper policies derived from those parameters. It centralizes knobs for crypto, HT/VHT/HE/EHT capability disablement, A-MSDU size, firmware restart, Bluetooth coexistence, power behavior, debug selection, external NVM, U-APSD, and device removal behavior.

## Important APIs/Data Structures
- `extern struct iwl_mod_params iwlwifi_mod_params` is the global configuration object.
- Enums describe power levels, HT disable/enable bits, A-MSDU sizes, and U-APSD disable masks.
- `struct iwl_mod_params` stores the actual module options.
- Inline helpers `iwl_enable_rx_ampdu()`, `iwl_enable_tx_ampdu()`, and `iwl_amsdu_size_to_rxb_size()` translate raw parameters into driver decisions.

## Control Flow
The helpers are simple policy checks. RX A-MPDU is disabled only when `IWL_DISABLE_HT_RXAGG` is set. TX A-MPDU is disabled by `IWL_DISABLE_HT_TXAGG`, explicitly enabled by `IWL_ENABLE_HT_TXAGG`, and otherwise enabled by default. A-MSDU-to-RX-buffer conversion accepts 8K/12K, reports unsupported values, and falls back to 4K for default/4K or invalid inputs.

## Dependencies
It depends on Linux basic types, spinlock/GFP declarations, and `KBUILD_MODNAME` for error reporting. Many iwlwifi files depend on this header to decide advertised capabilities and buffer sizing.

## Integration Points
NVM parsing and capability construction consult `disable_11n`, `disable_11ac`, `disable_11ax`, `disable_11be`, and `amsdu_size`. Transport reset behavior uses `fw_restart`. External NVM loading uses `nvm_file`.

## Risks
These parameters affect user-visible wireless capabilities and recovery behavior. Invalid A-MSDU values are tolerated with fallback, but still produce an error log. Changing enum numeric values can break module-parameter ABI; the 2K A-MSDU value is intentionally appended to avoid this.

## Test/Build Signals
Build coverage is broad because capability and transport files include the header. Runtime signals include advertised HT/VHT/HE/EHT capability changes under module parameters, RX buffer sizing, and firmware restart suppression when `fw_restart` is disabled.
