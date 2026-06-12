# Research: sources/linux/include/sound/hda_verbs.h

## Purpose
This header defines the HDA codec verb, parameter, widget capability, pin configuration, amplifier, power, converter, HDMI/DP, and vendor-specific bit constants. It is the shared vocabulary for constructing HDA commands and interpreting codec responses.

## Important APIs/Data Structures
The file is macro-only. Major groups include root node constants, GET and SET verb IDs (`AC_VERB_*`), parameter IDs (`AC_PAR_*`), widget capability fields (`AC_WCAP_*`), pin capability and pin-control bits, amplifier direction/channel/mute/gain bits, power state fields, converter stream/channel bits, EAPD, unsolicited response, digital converter, HDMI ELD/DIP/channel-allocation constants, and helper macros such as `get_wcaps_type`, `get_wcaps_channels`, and `get_defcfg_*`.

## Control Flow
HDA bus and codec code compose commands from node IDs, verbs, and parameters. Responses are masked and shifted using this header's constants to discover codec topology, build mixers and PCMs, program pins and converters, configure HDMI audio, and manage power states. The header itself has no executable control flow.

## Dependencies
The header has no include dependencies. It assumes standard integer and bit-manipulation contexts supplied by kernel includers.

## Integration Points
It is included by HDA core, codec, regmap, hwdep, and HDMI paths. The constants line up with `hda_register.h` controller command transport and `hda_codec.h` high-level codec configuration.

## Risks
These constants encode the hardware specification; accidental changes can silently misprogram codecs. Bitfield helpers must match the width and position of spec fields. Some HDMI and vendor verbs are hardware-specific, so generic code must avoid assuming universal support.

## Test/Build Signals
Build signals are broad compile use across HDA code. Runtime signals include successful widget parsing, correct pin default interpretation, valid PCM capability discovery, working jack events, and HDMI/DP audio features such as ELD and channel mapping.
