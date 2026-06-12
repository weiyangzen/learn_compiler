# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw.h

## Purpose
`libipw.h` is the public internal header for the legacy Intel `libipw` 802.11 support stack. It defines common frame formats, rates, scan/network records, security state, crypto operations, geography/channel data, TX buffers, RX statistics, device state, and exported helper prototypes used by ipw2x00 drivers.

## Important APIs/Data Structures
Central structures are `struct libipw_device`, `struct libipw_network`, `struct libipw_security`, `struct libipw_crypto_ops`, `struct libipw_crypt_info`, `struct libipw_crypt_data`, `struct libipw_txb`, `struct libipw_rx_stats`, and packed 802.11 management/data header variants. Inline helpers include `libipw_priv()`, `libipw_is_valid_mode()`, `libipw_get_hdrlen()`, `libipw_get_payload()`, `libipw_is_ofdm_rate()`, `libipw_is_cck_rate()`, `libipw_increment_scans()`, and `libipw_get_scans()`. Function prototypes cover allocation/free, RX/TX, wireless-extension security, geography helpers, crypto registration, and spy support.

## Control Flow
The header defines the object graph used by implementation files: drivers allocate a `net_device` plus `libipw_device`, fill capability fields and callbacks, then `libipw_xmit()` and `libipw_rx()` move frames through TX/RX conversion paths. Management frames update `libipw_network` entries and call driver callbacks. Wireless Extensions handlers update `libipw_security` and `libipw_crypt_info`; crypto modules register `libipw_crypto_ops` and are selected by name. Channel helpers operate on `libipw_geo`, and spy handlers update `iw_spy_data` if enabled.

## Dependencies
The header depends on Linux Ethernet, netdevice, Wireless Extensions, cfg80211, IEEE 802.11 constants, list heads, timers, spinlocks, sk_buffs, and module ownership. It is consumed by all listed `libipw_*.c` files and by ipw2x00 driver headers/implementation.

## Integration Points
`alloc_libipw()` initializes the structure declared here, RX/TX files consume frame constants and callback fields, crypto files implement `libipw_crypto_ops`, geography files manipulate `libipw_geo`, and wireless-extension files update `libipw_security`. Driver-specific code integrates by setting callbacks such as `set_security`, `hard_start_xmit`, `is_queue_full`, and management handlers.

## Risks
Packed frame structures and header-length helpers are protocol-sensitive; incorrect layout or subtype handling can corrupt frames. `libipw_device` combines driver callbacks, locks, crypto, network cache, and state flags, so field changes can ripple widely. Security fields use small arrays and bit flags that must stay synchronized with WEP key counts and crypto algorithms. Legacy Wireless Extensions and old crypto algorithms carry compatibility and maintenance risk.

## Test/Build Signals
Build signals include successful compilation of all `libipw` objects and ipw2x00 drivers with debug and wireless-extension configs. Runtime signals include correct scan list population, association callbacks, TX frame encapsulation, RX decapsulation, crypto key installation, channel validation, and iwspy event behavior.
