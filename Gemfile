source "https://rubygems.org"

ruby file: ".ruby-version"

gem "rails", "~> 8.1.0"
gem "pg", "~> 1.1"
gem "puma", "~> 7.2"
gem "sprockets-rails", "~> 3.4"
gem "importmap-rails", "~> 1.0"
gem "turbo-rails", "~> 2.0"
gem "stimulus-rails", "~> 1.3"
gem "jbuilder", "~> 2.11"
gem "redis", "~> 4.8"
gem "connection_pool", "< 3"
gem "redis-actionpack", "~> 5.3"
gem "bcrypt", "~> 3.1.7"
gem "tzinfo-data", platforms: %i[mingw mswin x64_mingw jruby]
gem "bootsnap", "~> 1.10"
gem "devise", "~> 5.0"
gem "strong_password", "~> 0.0.10"
gem "friendly_id", "~> 5.4"
gem "flipper", "~> 1.3.0"
gem "flipper-ui", "~> 1.3.0"
gem "flipper-active_record", "~> 1.3.0"
gem "dotenv-rails", "~> 2.7"
gem "rack-cors", "~> 1.1", require: "rack/cors"
gem "octokit", "~> 4.22"
gem "jwt", "~> 2.3"
gem "postmark-rails", "~> 0.21.0"
gem "ruby-duration", "~> 3.2"
gem "sidekiq", "< 8"
gem "http", "~> 5.0"
gem "haikunator", "~> 1.1"
gem "semantic", "~> 1.6"
gem "tailwindcss-rails", "~> 2.0"
gem "paper_trail", "~> 17.0"
gem "google-apis-androidpublisher_v3", "~> 0.16.0"
gem "googleauth", "~> 1.1"
gem "sentry-ruby", "~> 5.27"  # >= 5.27 for Rails structured logging / Sentry Logs
gem "sentry-rails", "~> 5.27"
gem "google-cloud-storage", "~> 1.37"
gem "down", "~> 5.3"
gem "faraday-retry", "~> 2.0"
gem "rubyzip", "~> 3.4"
gem "requestjs-rails", "~> 0.0.9"
gem "groupdate", "~> 6.1"
gem "pghero", "~> 4.1"
gem "aasm", "~> 5.3"
gem "positioning", "~> 0.4"
gem "after_commit_everywhere", "~> 1.2"
gem "retryable", "~> 3.0"
gem "lograge", "~> 0.12.0"
gem "ougai", "~> 2.0"
gem "amazing_print", "~> 1.4"
gem "memery", "~> 1.4"
gem "data_migrate", "~> 11.3"
gem "device_detector", "~> 1.0"
gem "strong_migrations", "~> 1.4"
gem "fast_blank", "~> 1.0"
gem "oj", "~> 3.13"
gem "ostruct", "~> 0.6" # used directly (OpenStruct); oj no longer pulls it in and it leaves default gems in Ruby 4.0
gem "easymon", "~> 1.6"
gem "github-ds", "~> 0.5.2"
gem "pagy", "~> 6.0"
gem "view_component", "~> 4.9"
gem "activerecord_json_validator", "~> 3.1"
gem "sidekiq-cron", "~> 2.4"
gem "google-apis-firebaseappdistribution_v1", "~> 0.1"
gem "google-apis-firebase_v1beta1", "~> 0.35.0"
gem "initials", "~> 0.4.3"
gem "rack-attack", "~> 6.7"
gem "posthog-ruby", "~> 3.1"
gem "discard", "~> 1.3"
gem "bugsnag-api", "~> 3.0"
gem "data-anonymization", "~> 0.9.2", require: false
gem "faker"
gem "json-schema", "~> 4.1"
gem "color", "~> 1.8"
gem "descope", "~> 1.0"
gem "invisible_captcha", "~> 2.3"
gem "csv", "~> 3.3"
gem "benchmark" # leaves default gems in Ruby 3.4; easymon loads it, so pin it explicitly
gem "google-cloud-bigquery", "~> 1.50.0"
gem "active_record_union", "~> 1.4"
gem "pg_search", "~> 2.3"
gem "redlock", "~> 2.0"
gem "svix", "~> 1.0"
gem "ruby-vips", "~> 2.2"
gem "image_processing", "~> 2.3.1" # ActiveStorage variant pipeline (wraps ruby-vips)

group :development, :test do
  gem "debug", platforms: %i[mri mingw x64_mingw]
  gem "rspec-rails"
  gem "factory_bot_rails"
  gem "pry"
  gem "brakeman", require: false
  gem "bundler-audit", require: false
  gem "pg_query"
  gem "prosopite"
  gem "standard", require: false
  gem "rubocop-rails", require: false
  gem "rubocop-rspec", require: false
  gem "rubocop-performance", require: false
  gem "rubocop-factory_bot", require: false
  gem "rubocop-rspec_rails", require: false
  gem "stateoscope"
  gem "erb_lint", require: false
  gem "parallel_rspec", "~> 2.4"
end

group :development do
  gem "annotaterb", "~> 4.23"
  gem "awesome_print"
  gem "web-console"
  gem "rack-mini-profiler", "~> 5.0", ">= 5.0.2"
  gem "letter_opener"
  gem "letter_opener_web"
  gem "pry-byebug"
  gem "readline"
end

group :test do
  gem "webmock"
  gem "simplecov"
  gem "webdrivers"
  gem "selenium-webdriver"
end
