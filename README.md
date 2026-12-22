## aScoreboard

Scoreboard plugin with api for multi-scoreboard servers.

Has:
- default scoreboard
- api support for new scoreboards
- command support for changing scoreboards
- custom scoreboards from config
- PlaceholderAPI support
- custom placeholder support trough API

## Shading

aScoreboard can be shaded into another plugin instead of being installed.

```java
@Override
public void onEnable() {
    aScoreboard.start();
}

@Override
public void onDisable() {
    aScoreboard.stop();
}
```

Config is read from the `config.yml` of that plugin, with the same keys as aScoreboard's own (`prefix` too).