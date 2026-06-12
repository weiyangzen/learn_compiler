# Research: sources/linux/drivers/net/wireless/ath/spectral_common.h

## Purpose
`spectral_common.h` defines shared FFT spectral scan sample formats exposed by ath drivers to userspace, primarily via debugfs-style binary sample streams.

## Important APIs and Data Structures
The header defines bin count constants, `enum ath_fft_sample_type`, `struct fft_sample_tlv`, and sample layouts `fft_sample_ht20`, `fft_sample_ht20_40`, `fft_sample_ath10k`, and `fft_sample_ath11k`. The fields carry frequency, RSSI/noise, magnitudes, timestamps, channel width, gain/power metadata, and variable FFT bin data.

## Control Flow
There is no runtime control flow. Producers fill these packed structures and consumers parse them by the leading TLV type and length.

## Dependencies
The file relies on fixed-width kernel types and endian annotations such as `__be16` and `__be64`. It has no local includes in the viewed subset.

## Integration Points
Ath spectral scan implementations in individual drivers use these layouts as a userspace ABI. Debugfs readers or tooling can interpret the TLV header and sample-specific payload.

## Risks
This is an ABI-like binary format. Field reordering, type changes, packing changes, or incorrect TLV lengths can break userspace decoders. The comment explicitly asks to keep type/length at the front. The visible snapshot ended mid-`fft_sample_ath11k` in the sampled output, so full-file build parsing is the reliable validation source.

## Test and Build Signals
Build signal is successful inclusion in spectral producers. Runtime tests should capture samples for HT20, HT20/40, ath10k, and ath11k formats where supported, verify TLV lengths/endian fields, and ensure userspace parsers can read the streams.
