# rcp.homeassistant

Home Assistant plugin for RCP.

## Build

	mvn -B verify

## Usage

Copy the built jar into the plugins directory of the RCP runtime:

	target/rcp.homeassistant-<version>.jar

The RCP runtime loads every `*.jar` found in the `plugins` directory next to
the application.

The `homeassistant.entities.tts` setting selects the TTS entity. Append a
colon and a provider-supported voice ID to select a voice for speech:

```properties
homeassistant.entities.tts=tts.piper:en_US-lessac-medium
```

Omit `:en_US-lessac-medium` to use the provider's default voice.
